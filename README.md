# Scalable Sentiment Analysis of Amazon Reviews Using Apache Spark

CSCI461 Introduction to Big Data, Fall 2026.

This project cleans 4 million Amazon reviews with Apache Spark, stores them in HDFS, and classifies each review as positive or negative. It also measures how the amount of training data (10%, 50%, 100%) affects accuracy and training time.

## Team

- Ibrahim Abdellatif
- Mohmoud Adel Khalil
- Donya Mousa

## Requirements

- Docker Desktop
- At least 8 GB of memory available to Docker (we used about 11.5 GB)
- About 25 GB of free disk space

## Run the project

1. Start the containers:

   ```
   docker compose up -d --build
   ```

2. Open Jupyter: http://127.0.0.1:8899/lab?token=bigdata
3. Open the `work` folder and run the notebooks in order:

| Notebook | What it does |
| --- | --- |
| `01_preprocessing.ipynb` | Downloads the data, loads it into HDFS, cleans it, and adds features |
| `02_models.ipynb` | Tunes Naive Bayes and Logistic Regression, then runs the data size experiment |

Shut down the kernel of the first notebook before you start the second one, to free memory.

The HDFS web page is at http://127.0.0.1:9871. To stop the containers, run `docker compose stop`.

## Data

The notebooks download the [Amazon reviews dataset](https://www.kaggle.com/datasets/yacharki/amazon-reviews-for-sa-binary-negative-positive-csv) from Kaggle. The data is not included in this repository.

To use your own text data, replace the files loaded in `01_preprocessing.ipynb` with a CSV that has the columns `class_index`, `review_title`, and `review_text`.

## Results

The scores and training times for each data size are saved in `notebooks/results/scaling_results.csv`.

## Ethical use

- The models make mistakes, so do not use them alone to judge a seller or a reviewer.
- The data is mostly English, so results for other languages are less reliable.
- Emails, links, and phone numbers are removed by pattern matching, which may miss some cases.

## License

The code is released under the MIT License. The dataset belongs to its original owners.
