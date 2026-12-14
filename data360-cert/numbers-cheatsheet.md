# Data 360: Numbers & Limits cheat sheet

Checked against Salesforce Help on 2026-12-12. ⭐ marks the ones missed in the 12-13 quiz.

## Connectors (how much history comes in)
| Fact | Number | Hook |
|---|---|---|
| ⭐ B2C Commerce, first connection | **30 days** of order history | "Commerce looks back one month" |
| B2C Commerce SalesOrder stream | **Hourly**, Upsert | |
| B2C Commerce do-not-track shoppers | **Not ingested** | |
| ⭐ MC Engagement engagement data (sends, opens, clicks) | **90 days** | "Email remembers a quarter" |
| ⭐ MC Engagement **Profile**-type data extension | **Entire dataset** | Profiles are complete; events are windowed |
| ⭐ CRM connector incremental refresh (batch) | About every **10 minutes** | "CRM = 10" |
| CRM connector periodic full refresh | **Off by default** on new streams | |

## Ingestion API
| Fact | Number | Hook |
|---|---|---|
| ⭐ Streaming request max payload | **200 KB** | Small and frequent |
| Streaming processing | About every **3 minutes** | Micro-batches, not instant |
| ⭐ Bulk CSV file max | **150 MB** | Big and rare |

## Identity resolution
| Fact | Number | Hook |
|---|---|---|
| ⭐ Match rules per ruleset | **10** | "10 rules × 10 criteria" |
| Match criteria per rule | **10** | |
| Scheduled ruleset run | At most **once a day** | |
| Rulesets per object per data space | ⚠️ Salesforce pages disagree (5 vs 2), low priority | |

## Insights
| Fact | Number | Hook |
|---|---|---|
| Calculated insight schedules | **1, 6, 12, 24 hours**, or Not Scheduled | |
| ⭐ Streaming insight window | **1 minute** to **24 hours** | "From a minute to a day" |
| ⭐ Streaming insight measures | **Count and Sum only** | "Streaming can only count and add" |

## Segments
| Fact | Number | Hook |
|---|---|---|
| Rapid publish | Every **1 or 4 hours** | |
| Standard publish | Every **12 or 24 hours** | |
| Rapid publish lookback on engagement data | **7 days** | |
| Rapid segments per org | **20** | |

Sources: Salesforce Help: [Data 360 Limits and Guidelines](https://help.salesforce.com/s/articleView?id=sf.c360_a_limits_and_guidelines.htm&type=5&language=en_US), [CDP Limits and Guidelines](https://help.salesforce.com/s/articleView?id=data.c360_a_limits_and_guidelines_cdp.htm&language=en_US&type=5), [B2C Commerce Connector](https://help.salesforce.com/s/articleView?id=sf.c360_a_commerce_cloud_connector.htm&language=en_US&type=5), [Connect MC Engagement](https://help.salesforce.com/s/articleView?id=sf.c360_a_marketing_cloud_data_sources.htm&language=en_US&type=5), [Data Stream Schedule](https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_data_stream_schedule.htm&type=5), [Schedule a Calculated Insight](https://help.salesforce.com/s/articleView?id=sf.c360_a_schedule_a_calculated_insight_in_data_cloud.htm&language=en_US&type=5), [Publish a Segment](https://help.salesforce.com/s/articleView?id=sf.c360_a_publish_segment.htm&language=en_US)
