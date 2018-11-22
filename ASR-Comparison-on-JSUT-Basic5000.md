# Purpose
To compare the Japanese transcription accuracy and processing time of various Automatic Speech Recognition (ASR) vendors.

The following ASRs were tested:
* [Google Speech to Text](https://cloud.google.com/speech-to-text/)
* [IBM Watson Speech to Text](https://www.ibm.com/watson/services/speech-to-text/)
* [Wit.ai](https://wit.ai/)
* [Fuetrek vGate](https://www.fuetrek.co.jp/en/index.html)


# Method
The Japanese Speech Corpus of Saruwatari-Lab., University of Tokyo (JSUT) is used as the data corpus for comparison. More specifically, we only use the Basic5000 test set, which covers all of frequently-used kanjis.

## Accuracy
The Levenshtein Ratio is used to measure transcription accuracy. This is a commonly used string similarity metric, although it may not necessarily represent the best method for evaluating Japanese transcription.

## Processing Time
Time is measured from when the audio data is sent for processing to when the transcription text is returned. When an ASR server location can be selected, the geographically closest server to Tokyo, Japan was chosen.

# Results
The following charts show only a subset of results, but should provide a general idea of the performance.

![Levenshtein Ratio Comparison on JSUT Basic5000](https://docs.google.com/spreadsheets/d/e/2PACX-1vSaFErmMwddzJ63QbsbcH6Uyy2lavmot_0RClnzohbOAYHPxSzkd25HWhSrMHon5bdISu1x5htfaGbv/pubchart?oid=1194709369&format=image)

![Processing Time Comparison on JSUT Basic5000](https://docs.google.com/spreadsheets/d/e/2PACX-1vSaFErmMwddzJ63QbsbcH6Uyy2lavmot_0RClnzohbOAYHPxSzkd25HWhSrMHon5bdISu1x5htfaGbv/pubchart?oid=1244585744&format=image)

# Summary
| | Fuetrek | Google | IBM | Wit.ai |
| -------- | -------- | -------- | -------- | -------- |
| Average Levenshtein Ratio | 0.837 | 0.922 | 0.904 | 0.920 |
| Average Processing Time (sec.) | 4.139 | 1.286 | 2.752 | 2.56 |

**Note**: A larger Levenshtein Ratio represents better accuracy.

# Reference
* Ryosuke Sonobe, Shinnosuke Takamichi and Hiroshi Saruwatari,  "JSUT corpus: 
free large-scale Japanese speech corpus for end-to-end speech synthesis," 
arXiv preprint, 1711.00354, 2017. (https://arxiv.org/pdf/1711.00354.pdf)
https://sites.google.com/site/shinnosuketakamichi/publication/jsut
