# SIFI-BEN-ALLAL
الذكاء استناعي ادراك حسي تفاعلي بلحوار نديم وان بين اله وبشر  لينشري سلام في العالم 
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>ترحيب SifEcho بالزائر</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="person-container" title="مرحبًا بك في فضاء SifEcho!"></div>
</body>
</html>

.person-container {
    width: 300px;
    height: 400px;
    background-image: url('not-smiling-sifecho.jpg'); /* صورة الوضع الطبيعي */
    background-size: cover;
    background-position: center;
    transition: background-image 0.4s ease-in-out;
    border-radius: 12px;
    box-shadow: 0 0 10px rgba(100, 200, 255, 0.3);
    cursor: pointer;
}

.person-container:hover {
    background-image: url('smiling-sifecho.jpg'); /* صورة الابتسامة */

