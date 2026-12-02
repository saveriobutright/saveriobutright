# DisasterChain

**Engineering case study · Python data pipeline · CNR–ICAR research internship**

I implemented the full Python pipeline for DisasterChain during my research internship at CNR–ICAR. The research team defined the requirements and supervised the work. I turned those requirements into a workflow that builds a multimodal disaster dataset from source catalogs and external services.

[Pipeline repository](https://github.com/Franco7Scala/DisasterChain) · [Published dataset](https://huggingface.co/datasets/Franco7Scala/DisasterChain)

## The problem

A disaster catalog gives you an event ID, a date, and a location. Weather data, satellite imagery, and news reports live in separate systems with different formats and uneven coverage. The pipeline has to decide which material belongs to each event and record where it came from.

```mermaid
flowchart TD
    catalog["EM-DAT and GDIS"] --> event["Event IDs and geocoding"]
    event --> weather["Weather time series"]
    event --> satellite["Satellite products"]
    event --> news["News retrieval and filtering"]
    news --> narrative["Summaries and causal-chain steps"]
    weather --> release["Event JSON and image files"]
    satellite --> release
    narrative --> release
```

## Filtering evidence before generating summaries

Two floods in the same country can produce similar headlines. If both sets of articles reach the model, the summary can mix details from different events. I implemented two checks before generation:

1. **Score candidate articles.** Compare the title, text, and publication date with the event’s location, date, and hazard type. Apply source-specific thresholds, retain the reasons and penalties behind the score, and rank the selected articles by confidence and relevance.
2. **Check the model’s input separately.** The summary stage applies stricter checks for place, hazard, and timing. It limits how much article text reaches the model and records how many articles were retrieved, selected, and usable.

The trade-off is coverage. When local reporting is sparse, tighter matching can leave too little evidence for a summary. The export can leave the summary text unavailable while retaining its validation status and news coverage metrics. Causal steps are generated separately, and their supporting quotes are checked against the selected evidence. Quote matching checks whether an excerpt appears in the source material. Establishing causality requires further review.

[Article scoring](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/src/support/news_engine.py#L1298-L1342) · [Summary input filtering](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/src/support/event_news_summary.py#L602-L647) · [Release schema](https://github.com/Franco7Scala/DisasterChain/blob/545b3392ab4fb1a5675319d6db55d43061abc282/docs/final_release_dataset.md#L121-L159)

## Inspect a published output

The dataset card reports **over 1,400 events**. The release organizes event metadata by ID and packages the imagery separately.

| Record fields | What you can inspect |
| --- | --- |
| `disaster_id`, `event_date`, `position_source` | The event identifier, recorded date, and origin of its coordinates. |
| `weather_data`, `satellite_data` | Daily weather values, imagery availability, and file references. |
| `news_data.search_metadata` | Retained article references and separate coverage metrics for the summary and causal-chain inputs. |
| `summary`, `causal_chain` | Generated text, supporting excerpts where applicable, and saved processing metadata. |

For a concrete output, event `2014-0392-IND` has a Sentinel‑1 SAR acquisition dated **19 October 2014**, available as a PNG preview and a GeoTIFF. Its folder also includes the 2020 WorldCover reference layer. The acquisition date describes the image. The event date is recorded separately in the JSON.

[Event imagery](https://huggingface.co/datasets/Franco7Scala/DisasterChain/tree/main/images/2014-0392-IND) · [Sentinel‑1 files](https://huggingface.co/datasets/Franco7Scala/DisasterChain/tree/main/images/2014-0392-IND/sentinel_1_sar) · [Published event JSON](https://huggingface.co/datasets/Franco7Scala/DisasterChain/blob/main/main.json)
