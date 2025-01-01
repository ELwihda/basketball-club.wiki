<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نادي كرة السلة</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #ffffff;
            color: #333;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #f58025;
            color: white;
            text-align: center;
            padding: 1rem 0;
        }

        .container {
            padding: 20px;
            max-width: 800px;
            margin: auto;
        }

        form {
            background-color: #f9f9f9;
            border: 1px solid #ddd;
            padding: 20px;
            border-radius: 5px;
        }

        form label {
            display: block;
            margin: 10px 0 5px;
        }

        form input, form select {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        form button {
            background-color: #f58025;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
        }

        form button:hover {
            background-color: #e66b00;
        }

        footer {
            text-align: center;
            padding: 10px 0;
            background-color: #f58025;
            color: white;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <header>
        <h1>مرحبًا بكم في نادي كرة السلة</h1>
    </header>

    <div class="container">
        <h2>التسجيل في النادي</h2>
        <form id="registration-form">
            <label for="full-name">الاسم الكامل:</label>
            <input type="text" id="full-name" name="full-name" required>

            <label for="birthdate">تاريخ الميلاد:</label>
            <input type="date" id="birthdate" name="birthdate" required>

            <label for="age-group">الفئة العمرية:</label>
            <select id="age-group" name="age-group" required>
                <option value="أقل من 12 سنة">أقل من 12 سنة</option>
                <option value="من 12 إلى 18 سنة">من 12 إلى 18 سنة</option>
                <option value="أكبر من 18 سنة">أكبر من 18 سنة</option>
            </select>

            <label for="phone">رقم الهاتف:</label>
            <input type="tel" id="phone" name="phone" required>

            <label for="email">البريد الإلكتروني:</label>
            <input type="email" id="email" name="email" required>

            <button type="submit">تسجيل</button>
        </form>
    </div>

    <footer>
        <p>© 2025 نادي كرة السلة. جميع الحقوق محفوظة.</p>
    </footer>
</body>
</html>
