<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      border-collapse: collapse;
      width: 100%;
    }

    th, td {
      text-align: left;
      padding: 8px;
    }

    th {
      background-color: #f2f2f2;
    }

    .matrix-table {
      border-collapse: collapse;
    }

    .matrix-table th, .matrix-table td {
      padding: 4px;
      text-align: center;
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
      <th>Scaler</th>
      <th>Data Type</th>
      <th>Replace 0</th>
      <th>Clipping</th>
      <th>Avg Report</th>
      <th>Test Confusion Matrix</th>
      <th>Train Confusion Matrix</th>
    </tr>
    <tr>
      <td>Model 1</td>
      <td>C1</td>
      <td>Weight1</td>
      <td>Iterations1</td>
      <td>Std1</td>
      <td>SVD1</td>
      <td>Scaler1</td>
      <td>Data Type1</td>
      <td>Replace 01</td>
      <td>Clipping1</td>
      <td>Avg Report1</td>
      <td>
        <table class="matrix-table">
          <tr>
            <th></th>
            <th>Class A</th>
            <th>Class B</th>
            <th>Class C</th>
          </tr>
          <tr>
            <th>Class A</th>
            <td>Value</td>
            <td>Value</td>
            <td>Value</td>
          </tr>
          <tr>
            <th>Class B</th>
            <td>Value</td>
            <td>Value</td>
            <td>Value</td>
          </tr>
          <tr>
            <th>Class C</th>
            <td>Value</td>
            <td>Value</td>
            <td>Value</td>
          </tr>
        </table>
      </td>
      <td>
        <table class="matrix-table">
          <tr>
            <th></th>
            <th>Class A</th>
            <th>Class B</th>
            <th>Class C</th>
          </tr>
          <tr>
            <th>Class A</th>
            <td>Value</td>
            <td>Value</td>
            <td>Value</td>
          </tr>
          <tr>
            <th>Class B</th>
            <td>Value</td>
            <td>Value</td>
            <td>Value</td>
          </tr>
          <tr>
            <th>Class C</th>
            <td>Value</td>
            <td>Value</td>
            <td>Value</td>
          </tr>
        </table>
      </td>
    </tr>
    <!-- Add more rows as needed -->
  </table>
</body>
</html>
