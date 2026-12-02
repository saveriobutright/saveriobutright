# DisasterChain

**Engineering case study · Python data pipeline · CNR–ICAR research internship**

I developed the primary Python codebase for DisasterChain and ran the data generation pipeline during my research internship at CNR–ICAR. The research team defined the methodology and supervised the work. The public dataset card reports coverage of **over 1,400 disaster events**.

[Pipeline repository](https://github.com/Franco7Scala/DisasterChain) · [Published dataset](https://huggingface.co/datasets/Franco7Scala/DisasterChain)

## How the pipeline joins the data

EM-DAT supplies the event identity and reported impacts. Using that ID as the common key, the pipeline resolves a geographic reference and gathers weather, satellite, and documentary data. Weather and satellite records share a **21-day index** from ten days before to ten days after the event. The satellite search uses a roughly **20 × 20 km area** centered on the resolved location. This area defines what to retrieve. The actual extent of the disaster may differ.

```mermaid
flowchart TD
    catalog["EM-DAT and geographic sources"] --> event["Event ID, date, and coordinates"]
    event --> weather["Weather series"]
    event --> satellite["Satellite acquisitions"]
    event --> news["Event-specific reporting"]
    news --> narrative["Summaries and causal-chain steps"]
    weather --> export["Event JSON and imagery package"]
    satellite --> export
    narrative --> export
```

[Pipeline overview](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/README.md) · [Temporal alignment and imagery schema](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/docs/final_release_dataset.md#L65-L112)

## Filtering evidence before generation

Two floods in the same country can produce similar headlines. Passing both sets of articles to a language model can mix their locations or impacts. The news stage scores candidates against the event’s location, date, and hazard, then applies source-specific thresholds. The summary stage applies a stricter check before selecting text for the prompt.

```mermaid
flowchart TD
    candidates["Candidate articles"] --> score["Score and rank against event metadata"]
    score --> gate{"Passes the summary input checks?"}
    gate -->|Yes| context["Eligible for the summary prompt"]
    gate -->|No| reject["Excluded from the summary prompt"]
    context --> summary["Generate and validate the summary"]
```

Stricter matching trades coverage for relevance. The release preserves how many articles were retrieved, selected, and usable for each generation stage. When evidence is insufficient, the export can omit the summary text and keep its status. The public causal-chain implementation also checks supporting quotes against the selected news text and drops steps whose quotes fail the check. A matched quote establishes textual support. A causal claim still requires its own evaluation.

[Article scoring](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/src/support/news_engine.py#L1298-L1342) · [Summary input checks](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/src/support/event_news_summary.py#L602-L647) · [Quote validation](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/src/support/event_news_summary.py#L979-L1009)

## What the export preserves

| Situation | How it is represented |
| --- | --- |
| An impact value is unavailable | The export records it as unavailable and preserves measured zeros. |
| A satellite has no acquisition for a day | The day remains in the index with a `no_scene` status. |
| An image is included in the release | The event record references its file. The package manifest records size and SHA-256 for integrity checks. |

For a concrete example, event **`2014-0392-IND`** includes a Sentinel-1 SAR acquisition dated **19 October 2014**, available as a PNG preview and a GeoTIFF. Its folder also includes the 2020 WorldCover reference layer. The date in the image filename refers to the acquisition. The event date is stored separately.

[Export format and manifest](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/docs/final_release_dataset.md#L19-L43) · [Sentinel-1 files](https://huggingface.co/datasets/Franco7Scala/DisasterChain/tree/main/images/2014-0392-IND/sentinel_1_sar) · [Published event JSON](https://huggingface.co/datasets/Franco7Scala/DisasterChain/blob/main/main.json)
