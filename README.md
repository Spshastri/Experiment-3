<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Registration Form</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<h1>Registration Form</h1>

<form>
    <label for="name">Full Name:</label>
    <input type="text" id="name" name="name" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password" required>

    
    <label>Gender:</label>
    <div class="gender-options">
        <label><input type="checkbox" name="gender" value="male"> Male</label>
        <label><input type="checkbox" name="gender" value="female"> Female</label>
        <label><input type="checkbox" name="gender" value="other"> Other</label>
    </div>

    <label>Course:</label>
    <div class="courses">
        <label><input type="checkbox" name="course" value="bca"> BCA</label>
        <label><input type="checkbox" name="course" value="bsc"> B.Sc</label>
        <label><input type="checkbox" name="course" value="bcom"> B.Com</label>
    </div>

    <button type="submit">Register</button>
</form>



</body>
</html>
