<!DOCTYPE html>
<html>

<head>
  <style>
    table {
      font-family: Arial, sans-serif;
      border-collapse: collapse;
      width: 100%;
    }

    td,
    th {
      border: 1px solid #ddd;
      padding: 8px;
    }

    th {
      background-color: #f2f2f2;
    }
  </style>
</head>

<body>
  <table>
    <tr>
      <th>Model</th>
      <th>C</th>
      <th>Weight</th>
      <th>Iterations</th>
      <th>Std</th>
      <th>SVD</th>
      <th>Normal</th>
      <th>Data Type</th>
      <th>F1 Score</th>
      <th>Confusion Matrix</th>
    </tr>
    <tr>
      <td>logistic</td>
      <td>0.001</td>
      <td>balance</td>
      <td>1000</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
              precision    recall  f1-score   support
           0       0.33      0.26      0.29        39
           1       0.65      0.69      0.67       127
           2       0.29      0.31      0.30        48
           3       0.00      0.00      0.00         5
    accuracy                           0.52       219
   macro avg       0.32      0.32      0.32       219
weighted avg       0.50      0.52      0.51       219
        </pre>
      </td>
      <td>[[10 19 10 0]
 [13 88 24 2]
 [6 26 15 1]
 [1 2 2 0]]</td>
    </tr>
    <tr>
      <td>logistic</td>
      <td>0.0001</td>
      <td>balance</td>
      <td>1000</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
              precision    recall  f1-score   support
           0       0.27      0.36      0.31        39
           1       0.68      0.54      0.61       127
           2       0.30      0.40      0.34        48
           3       0.00      0.00      0.00         5
    accuracy                           0.47       219
   macro avg       0.31      0.32      0.31       219
weighted avg       0.51      0.47      0.48       219
        </pre>
      </td>
      <td>[[14 13 12 0]
 [27 69 29 2]
 [10 18 19 1]
 [1 1 3 0]]</td>
    </tr>
    <tr>
      <td>logistic</td>
      <td>0.00001</td>
      <td>balance</td>
      <td>1000</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
             precision    recall  f1-score   support
           0       0.27      0.44      0.33        39
           1       0.66      0.36      0.47       127
           2       0.24      0.29      0.26        48
           3       0.00      0.00      0.00         5
    accuracy                           0.35       219
   macro avg       0.29      0.27      0.27       219
weighted avg       0.48      0.35      0.39       219
        </pre>
      </td>
      <td>[[17 11 9 2]
 [28 46 33 20]
 [16 12 14 6]
 [2 1 2 0]]</td>
    </tr>
    <tr>
      <td>cv -5</td>
      <td>-</td>
      <td>balance</td>
      <td>100</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
         precision    recall  f1-score   support
           0       0.32      0.28      0.30        39
           1       0.65      0.67      0.66       127
           2       0.31      0.33      0.32        48
           3       0.00      0.00      0.00         5
    accuracy                           0.51       219
   macro avg       0.32      0.32      0.32       219
weighted avg       0.50      0.51      0.51       219
        </pre>
      </td>
      <td></td>
    </tr>
    <tr>
      <td>cv 10</td>
      <td>-</td>
      <td>balance</td>
      <td>100</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
   precision    recall  f1-score   support
           0       0.38      0.26      0.31        39
           1       0.62      0.70      0.66       127
           2       0.27      0.27      0.27        48
           3       0.00      0.00      0.00         5
    accuracy                           0.51       219
   macro avg       0.32      0.31      0.31       219
weighted avg       0.49      0.51      0.50       219
        </pre>
      </td>
      <td>[[10 21 8 0]
 [11 89 27 0]
 [4 30 13 1]
 [1 3 1 0]]</td>
    </tr>
    <tr>
      <td>cv 3</td>
      <td>-</td>
      <td>balance</td>
      <td>100</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
         precision    recall  f1-score   support
           0       0.38      0.26      0.31        39
           1       0.62      0.69      0.65       127
           2       0.25      0.25      0.25        48
           3       0.00      0.00      0.00         5
    accuracy                           0.50       219
   macro avg       0.31      0.30      0.30       219
weighted avg       0.48      0.50      0.49       219
        </pre>
      </td>
      <td>[[10 21 8 0]
 [11 88 26 2]
 [4 31 12 1]
 [1 2 2 0]]</td>
    </tr>
    <tr>
      <td>linear</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
       precision    recall  f1-score   support
           0       0.26      0.13      0.17        39
           1       0.60      0.69      0.64       127
           2       0.22      0.23      0.22        48
           3       0.00      0.00      0.00         5
    accuracy                           0.47       219
   macro avg       0.27      0.26      0.26       219
weighted avg       0.44      0.47      0.45       219
        </pre>
      </td>
      <td></td>
    </tr>
    <tr>
      <td>logistic</td>
      <td>0.001</td>
      <td>balance</td>
      <td>1000</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Raw</td>
      <td>
        <pre>
              precision    recall  f1-score   support
           0       0.33      0.26      0.29        39
           1       0.65      0.69      0.67       127
           2       0.29      0.31      0.30        48
           3       0.00      0.00      0.00         5
    accuracy                            0.52       219
   macro avg       0.32      0.32      0.32       219
weighted avg       0.50      0.52      0.51       219
        </pre>
      </td>
      <td>[[10 19 10 0]
 [13 88 24 2]
 [6 26 15 1]
 [1 2 2 0]]</td>
    </tr>
    <tr>
      <td>logistic</td>
      <td>0.001</td>
      <td>balance</td>
      <td>1000</td>
      <td>-</td>
      <td>1094</td>
      <td>-</td>
      <td>Normalized</td>
      <td>
        <pre>
              precision    recall  f1-score   support
           0       0.33      0.26      0.29        39
           1       0.65      0.69      0.67       127
           2       0.29      0.31      0.30        48
           3       0.00      0.00      0.00         5
    accuracy                            0.52       219
   macro avg       0.32      0.32      0.32       219
weighted avg       0.50      0.52      0.51       219
        </pre>
      </td>
      <td>[[10 19 10 0]
 [13 88 24 2]
 [6 26 15 1]
 [1 2 2 0]]</td>
    </tr>
  </table>
</body>

</html>
