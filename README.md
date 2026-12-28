# Handwritten letter recognition

This project trains models to recognize handwritten letters A to E from small images. It was a three-person project for a Business Analytics class at UT Arlington, Spring 2026.

## Results

| Model | Accuracy |
| --- | --- |
| Random forest, all pixels | about 93% |
| Nearest neighbors, compressed data | about 93% |
| Logistic regression, compressed data | about 88% |
| Decision tree, all pixels | about 87% |

- With only our group's 225 samples, the random forest got about 81%. With 2,582 samples from 11 groups, it got about 93%.
- We tried describing each letter with four numbers, like total ink. That only got about 39%.
- We compressed the 784 pixel values down to 100, and nearest neighbors still did as well as the random forest.
- Most mistakes were between letters that look alike, such as B and D.

## How we did it

We used [Orange](https://orangedatamining.com/), a visual data mining tool, and compared five models on three versions of the data with 10-fold cross-validation.

The workflow is in [workflow.ows](workflow.ows). The handwriting samples came from classmates, so they aren't included, and the workflow won't run without a data file.

## My part

I worked on every part of it, mostly structure and keeping the group coordinated.
