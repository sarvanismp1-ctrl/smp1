<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Student Records Management</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', sans-serif;
}

body{
    background:#121212;
    color:#ffffff;
    display:flex;
}

/* Sidebar */
.sidebar{
    width:250px;
    height:100vh;
    background:#1e1e1e;
    padding:20px;
    position:fixed;
}

.sidebar h2{
    text-align:center;
    margin-bottom:30px;
    color:#4da6ff;
}

.sidebar ul{
    list-style:none;
}

.sidebar ul li{
    padding:15px;
    margin:10px 0;
    background:#2a2a2a;
    border-radius:8px;
    cursor:pointer;
    transition:0.3s;
}

.sidebar ul li:hover{
    background:#4da6ff;
}

/* Main Content */
.main{
    margin-left:270px;
    width:100%;
    padding:20px;
}

.header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:20px;
}

.header h1{
    color:#4da6ff;
}

/* Dashboard Cards */
.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
    margin-bottom:25px;
}

.card{
    background:#1e1e1e;
    padding:20px;
    border-radius:12px;
    box-shadow:0 0 10px rgba(0,0,0,0.3);
}

.card h3{
    color:#4da6ff;
    margin-bottom:10px;
}

/* Tables */
.table-container{
    background:#1e1e1e;
    padding:20px;
    border-radius:12px;
    margin-bottom:25px;
}

table{
    width:100%;
    border-collapse:collapse;
}

th{
    background:#4da6ff;
    color:white;
    padding:12px;
}

td{
    padding:12px;
    border-bottom:1px solid #333;
    text-align:center;
}

tr:hover{
    background:#2c2c2c;
}

/* Form */
.form-container{
    background:#1e1e1e;
    padding:20px;
    border-radius:12px;
}

input, select{
    width:100%;
    padding:10px;
    margin:10px 0;
    border:none;
    border-radius:6px;
    background:#2c2c2c;
    color:white;
}

button{
    background:#4da6ff;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:6px;
    cursor:pointer;
}

button:hover{
    background:#2f8fff;
}
</style>
</head>

<body>

<!-- Sidebar -->
<div class="sidebar">
    <h2>Student Portal</h2>

    <ul>
        <li>Dashboard</li>
        <li>Student Records</li>
        <li>Attendance</li>
        <li>Academic Details</li>
        <li>Reports</li>
        <li>Settings</li>
    </ul>
</div>

<!-- Main Content -->
<div class="main">

    <div class="header">
        <h1>Student Records Dashboard</h1>
    </div>

    <!-- Statistics -->
    <div class="cards">

        <div class="card">
            <h3>Total Students</h3>
            <p>250</p>
        </div>

        <div class="card">
            <h3>Present Today</h3>
            <p>220</p>
        </div>

        <div class="card">
            <h3>Absent Today</h3>
            <p>30</p>
        </div>

        <div class="card">
            <h3>Average Attendance</h3>
            <p>88%</p>
        </div>

    </div>

    <!-- Student Records -->
    <div class="table-container">
        <h2>Student Records</h2>

        <table>
            <tr>
                <th>Roll No</th>
                <th>Name</th>
                <th>Course</th>
                <th>Semester</th>
            </tr>

            <tr>
                <td>Enter Data</td>
                <td>Enter Data</td>
                <td>Enter Data</td>
                <td>Enter Data</td>
            </tr>

            <tr>
                <td>Enter Data</td>
                <td>Enter Data</td>
                <td>Enter Data</td>
                <td>Enter Data</td>
            </tr>
        </table>
    </div>

    <!-- Attendance -->
    <div class="table-container">
        <h2>Attendance Records</h2>

        <table>
            <tr>
                <th>Roll No</th>
                <th>Student Name</th>
                <th>Status</th>
                <th>Attendance %</th>
            </tr>

            <tr>
                <td>Enter Data</td>
                <td>Enter Data</td>
                <td>Present/Absent</td>
                <td>00%</td>
            </tr>

            <tr>
                <td>Enter Data</td>
                <td>Enter Data</td>
                <td>Present/Absent</td>
                <td>00%</td>
            </tr>
        </table>
    </div>

    <!-- Add Student Form -->
    <div class="form-container">
        <h2>Add New Student</h2>

        <input type="text" placeholder="Student Name">
        <input type="text" placeholder="Roll Number">
        <input type="text" placeholder="Course">
        <input type="text" placeholder="Semester">

        <select>
            <option>Select Attendance Status</option>
            <option>Present</option>
            <option>Absent</option>
        </select>

        <button>Add Record</button>
    </div>

</div>

</body>
</html>
