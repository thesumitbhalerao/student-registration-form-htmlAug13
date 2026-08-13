# 🎓 Student Registration Form

A simple and structured **Student Registration Form** created using **HTML**

This project was created as part of my HTML learning journey to practice different form elements and table-based alignment.

## 📌 Project Overview

The form collects basic personal, academic, technical skill, and contact information from a student.

The complete form is aligned using an HTML `<table>` without using CSS or JavaScript.

## Live Demo : https://thesumitbhalerao.github.io/student-registration-form-htmlAug13/

## ✨ Features

* Personal Information
* First Name and Last Name
* Email Address
* Mobile Number
* Date of Birth
* Gender Selection
* College Name
* Education Dropdown
* Current Year Dropdown
* Technical Skills
* Address
* City
* State Selection
* Save Button
* Cancel / Reset Button

## 🧑‍💻 HTML Concepts Practiced

### 1. Table

The `<table>` element is used to align the registration form.

```html
<table border="3" cellpadding="10">
```

### 2. Input Fields

Different input types are used for collecting information.

```html
<input type="text">
<input type="email">
<input type="tel">
<input type="date">
```

### 3. Radio Buttons

Radio buttons are used for selecting one gender option.

```html
<input type="radio" name="gender" value="male">
```

### 4. Checkboxes

Checkboxes allow the user to select multiple technical skills.

```html
<input type="checkbox" name="skills" value="html">
```

### 5. Dropdown

The `<select>` and `<option>` tags are used to create dropdown menus.

```html
<select name="education">
    <option value="">Select Education</option>
    <option value="bsc">B.Sc Computer Science</option>
    <option value="mca">MCA</option>
</select>
```

### 6. Textarea

The `<textarea>` element is used to enter a complete address.

```html
<textarea name="address" rows="6" cols="45"></textarea>
```

### 7. Form

The `<form>` element contains all registration fields.

```html
<form action="" method="get">
```

## 📂 Project Structure

```text
student-registration-form-html/
│
├── index.html
└── README.md
```

## 🚀 How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a web browser.
4. Fill in the registration form.
5. Use the **Save** button to submit the form.
6. Use the **Cancel** button to reset the form.

## 🎯 Learning Objective

The main objective of this project is to understand and practice HTML form elements, including:

* `<form>`
* `<table>`
* `<input>`
* `<label>`
* `<select>`
* `<option>`
* `<textarea>`
* Radio buttons
* Checkboxes
* Submit and reset buttons

## 👨‍💻 Author

**Sumit Vinod Bhalerao**

B.Sc. Computer Science

## 📚 Project Type

**HTML Practice Project / Student Registration Form**

---

⭐ This project is part of my ongoing Web Development learning journey.
