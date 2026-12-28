# Reading handwritten letters

A machine learning project that recognizes handwritten letters A to E from small images. It was a three-person project for a Business Analytics course at UT Arlington, Spring 2026.

## Result

The best model, a random forest, was right about **93%** of the time.

| Model | Accuracy |
| --- | --- |
| Random forest, all pixels | about 93% |
| Nearest neighbors, compressed data | about 93% |
| Logistic regression, compressed data | about 88% |
| Decision tree, all pixels | about 87% |

## What we learned

- **More varied data beats a cleverer model.** The same random forest reached about 81% with one group's 225 samples and about 93% with 2,582 samples from 11 groups.
- **Simple summaries were not enough.** Describing each letter with four numbers, such as total ink, gave only about 39%.
- **Data can be compressed safely.** We cut 784 pixel values to 100 components and nearest neighbors still did as well as the best model.
- **Mistakes make sense.** Letters with similar shapes, such as B and D, were confused most.

## How it was done

[Orange](https://orangedatamining.com/), a visual data mining tool. We compared five models on three versions of the data with 10-fold cross-validation. The workflow is in [workflow.ows](workflow.ows). The handwriting samples are not included because they came from classmates, so the workflow needs a data file before it will run.

## My part

I had a hand in every part of the project, mostly structure and coordination.
