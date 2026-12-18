![Mohammed Yassine BELARBI — AI & Big Data student at OFPPT](terminal.png)

[LinkedIn](https://www.linkedin.com/in/mohammed-yassine-belarbi-02a6703a9/) · [Coursework](https://github.com/Yassine-022/IA_Grps) · Casablanca, Morocco

I’m Yassine, a second-year AI & Big Data student at **OFPPT**. I build data pipelines and study how to tell when a model is wrong. One of my projects starts with a reading from a simulated wind turbine.

## [Wind farm monitoring](https://github.com/Yassine-022/wind-farm-monitoring)

How do you spot a problem in a live data stream and still keep a history you can query later?

```text
3 simulated turbines  →  MQTT  →  Python validator
                                      ├── Redis Streams  →  MongoDB  →  Power BI
                                      └── Prometheus     →  Grafana
```

The Python consumer validates incoming JSON before writing to Redis Streams. I count received, rejected and stored messages separately for each turbine. If a chart goes quiet, I can check whether messages stopped arriving or failed validation. Grafana shows the live metrics, while Power BI uses exports from MongoDB to explore historical trends.

## Three more questions I explored

| Question | What I did and learned | Tools |
| :--- | :--- | :--- |
| [Which statistics distinguish UFC winners?](https://github.com/Yassine-022/ufc-fight-etl) | I cleaned **6,012 fights**, retained **3,918** and compared striking, age and reach across weight classes in six analyses. | Talend Open Studio, Python, ETL |
| [Can a classifier be 94% accurate and still miss most positives?](https://github.com/Yassine-022/stroke-classification) | On a stroke dataset with 62 positive cases in the test set, a random forest after PCA achieved **94% accuracy** but only **2% recall** for the positive class. Logistic regression reached **76% recall** at 73% accuracy. | Python, pandas, scikit-learn |
| [Did engagement differ by post format?](https://github.com/Yassine-022/social-media-engagement) | Our team studied **2,000 posts** across four platforms. We found no statistically significant difference across formats in this sample (ANOVA, p = 0.4953). | Python, ANOVA, Tukey’s test |

## What I’m studying

- **Data engineering** — SQL, MySQL, MongoDB, Redis and distributed processing with Spark, Hadoop and Hive.
- **Machine learning** — classification, model evaluation and dimensionality reduction.
- **Infrastructure** — Docker Compose, Kafka and the basics of Azure.

How do you handle late sensor readings in your pipelines? [Get in touch on LinkedIn](https://www.linkedin.com/in/mohammed-yassine-belarbi-02a6703a9/).
