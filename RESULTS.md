<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 14">
<link id=Main-File rel=Main-File
href="file:///C:\Users\omrin\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\omrin\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:177;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{white-space:normal;}
.xl64
	{text-align:center;}
.xl65
	{text-align:center;
	vertical-align:middle;}
.xl66
	{text-align:center;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>



model | c | weight | iterations | std | svd | normal | data type |   | f1score | confusion matrix
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
logistic | 0.001 | balance | 1000 | - | 1094 | - | Raw |   | precision    recall    f1-score   support                     0       0.33      0.26      0.29        39                1       0.65      0.69      0.67       127                2       0.29      0.31      0.30        48                3       0.00      0.00      0.00         5              accuracy                           0.52       219        macro avg       0.32      0.32      0.32       219     weighted avg       0.50      0.52      0.51       219          test score:  0.5159817351598174     train score:  0.9954337899543378 | [[10 19 10  0]      [13 88 24  2]      [ 6 26 15  1]      [ 1    2  2  0]]
logistic | 0.0001 | balance | 1000 | - | 1094 | - | Raw |   | precision    recall    f1-score   support                     0       0.27      0.36      0.31        39                1       0.68      0.54      0.61       127                2       0.30      0.40      0.34        48                3       0.00      0.00      0.00         5              accuracy                           0.47       219        macro avg       0.31      0.32      0.31       219     weighted avg       0.51      0.47      0.48       219          test score:  0.4657534246575342     train score:  0.8242009132420092 | [[14 13 12  0]      [27 69 29  2]      [10 18 19  1]      [ 1    1  3  0]]
logistic | 0.00001 | balance | 1000 | - | 1094 | - | Raw |   | precision    recall    f1-score   support                     0       0.27      0.44      0.33        39                1       0.66      0.36      0.47       127                2       0.24      0.29      0.26        48                3       0.00      0.00      0.00         5              accuracy                           0.35       219        macro avg       0.29      0.27      0.27       219     weighted avg       0.48      0.35      0.39       219          test score:  0.3515981735159817     train score:  0.4977168949771689 | [[17 11  9    2]      [28 46 33 20]      [16 12 14  6]      [ 2    1  2  0]]
cv -5 | - | balance | 100 | - | 1094 | - | Raw |   | precision    recall    f1-score   support                     0       0.32      0.28      0.30        39                1       0.65      0.67      0.66       127                2       0.31      0.33      0.32        48                3       0.00      0.00      0.00         5              accuracy                           0.51       219        macro avg       0.32      0.32      0.32       219     weighted avg       0.50      0.51      0.51       219          test score:  0.5114155251141552     train score:  0.9794520547945206 |  
cv 10 | - | balance | 100 | - | 1094 | - | raw |   | precision    recall    f1-score   support                     0       0.38      0.26      0.31        39                1       0.62      0.70      0.66       127                2       0.27      0.27      0.27        48                3       0.00      0.00      0.00         5              accuracy                           0.51       219        macro avg       0.32      0.31      0.31       219     weighted avg       0.49      0.51      0.50       219          test score:  0.5114155251141552     train score:  1.0 | [[10 21  8    0]      [11 89 27  0]      [ 4 30 13  1]      [ 1    3  1  0]]
cv 3 | - | balance | 100 | - | 1094 | - | raw |   | precision    recall    f1-score   support                     0       0.38      0.26      0.31        39                1       0.62      0.69      0.65       127                2       0.25      0.25      0.25        48                3       0.00      0.00      0.00         5              accuracy                           0.50       219        macro avg       0.31      0.30      0.30       219     weighted avg       0.48      0.50      0.49       219          test score:  0.502283105022831     train score:  1.0 | [[10 21  8    0]      [11 88 26  2]      [ 4 31 12  1]      [ 1    2  2  0]]
linear | - | - | - | - | 1094 | - | raw | - | precision    recall    f1-score   support                     0       0.26      0.13      0.17        39                1       0.60      0.69      0.64       127                2       0.22      0.23      0.22        48                3       0.00      0.00      0.00         5              accuracy                           0.47       219        macro avg       0.27      0.26      0.26       219     weighted avg       0.44      0.47      0.45       219          test score:  0.4748858447488584     train score:  1.0 |  
logistic | 0.001 | balance | 1000 | - | 1094 | - | Raw |   | precision    recall    f1-score   support                     0       0.33      0.26      0.29        39                1       0.65      0.69      0.67       127                2       0.29      0.31      0.30        48                3       0.00      0.00      0.00         5              accuracy                           0.52       219        macro avg       0.32      0.32      0.32       219     weighted avg       0.50      0.52      0.51       219          test score:  0.5159817351598174     train score:  0.9954337899543378 | [[10 19 10  0]      [13 88 24  2]      [ 6 26 15  1]      [ 1    2  2  0]]



</body>

</html>
