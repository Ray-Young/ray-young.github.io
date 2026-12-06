---
layout: post
title: "K-Means Clustering and K-Means++ Initialization"
date: 2017-10-11
comments: true
tags: [Data Mining, Machine Learning]
---

K-means is an iterative clustering algorithm. Given a dataset and a chosen number of clusters, `k`, it groups points around `k` centroids. The starting centroids can strongly affect the result, which is why K-means++ uses a more deliberate initialization strategy.

## The K-means loop

The algorithm alternates between two steps:

1. Assign each point to its nearest centroid.
2. Recompute each centroid as the mean of the points assigned to it.

Repeat until the assignments stop changing or another stopping condition is met. Because the algorithm begins with initial centroids, different initializations can lead to different results.

![Example K-means clustering][1]

![Clustering results with different initial centers][2]

## K-means++ initialization

K-means++ selects initial centers to spread them across the data:

1. Choose the first center at random from the data points.
2. For each point, let `D(x)` be its distance to the nearest center already chosen.
3. Choose the next center with probability proportional to `D(x)^2`.
4. Repeat until `k` centers have been selected.
5. Run the usual K-means assignment and update steps.

This initialization often produces better starting centers than choosing all centers uniformly at random, though it does not guarantee the global optimum.

![K-means++ initialization example][3]

The [sample implementation][4] applies K-means++ to a dataset.

[1]: {{ '/assets/kmeans/image1.png' | relative_url }}
[2]: {{ '/assets/kmeans/image2.png' | relative_url }}
[3]: {{ '/assets/kmeans/image3.png' | relative_url }}
[4]: https://github.com/CS506-Boston-University/homework-2-1-Ray-Young
