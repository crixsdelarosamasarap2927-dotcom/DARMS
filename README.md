<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>DARMS - Digital Academic Requirement Monitoring System</title>

<!-- EMAILJS -->
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>

<style>

/* =========================
   GENERAL
========================= */

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f3f5f9;
    color: #222;
}

.hidden {
    display: none !important;
}

button {
    cursor: pointer;
}


/* =========================
   HEADER
========================= */

.header {
    background: #1e3a8a;
    color: white;
    text-align: center;
    padding: 28px 15px;
}

.header h1 {
    margin: 0;
    font-size: 32px;
}

.header p {
    margin: 8px 0 0;
}


/* =========================
   AUTH
========================= */

.auth-container {
    max-width: 430px;
    margin: 40px auto;
    padding: 15px;
}

.auth-card {
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.12);
}

.logo {
    text-align: center;
    margin-bottom: 25px;
}

.logo h1 {
    color: #1e3a8a;
    margin-bottom: 5px;
}

.logo p {
    color: #666;
    font-size: 14px;
}

.auth-card h2 {
    text-align: center;
    margin-bottom: 25px;
}

label {
    display: block;
    margin-top: 14px;
    margin-bottom: 6px;
    font-weight: bold;
}

input,
select {
    width: 100%;
    padding: 13px;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 15px;
    background: white;
}

.primary-btn {
    width: 100%;
    padding: 13px;
    margin-top: 20px;
    border: none;
    border-radius: 7px;
    background: #1e3a8a;
    color: white;
    font-size: 16px;
    font-weight: bold;
}

.primary-btn:active {
    opacity: 0.8;
}

.switch-text {
    text-align: center;
    margin-top: 20px;
    color: #666;
}

.link-btn {
    background: none;
    border: none;
    color: #1e3a8a;
    font-weight: bold;
}

.message {
    text-align: center;
    font-weight: bold;
    margin-top: 15px;
}


/* =========================
   DASHBOARD HEADER
========================= */

.dashboard-header {
    background: #1e3a8a;
    color: white;
    padding: 18px 22px;

    display: flex;
    justify-content: space-between;
    align-items: center;
}

.dashboard-header h1 {
    margin: 0;
    font-size: 25px;
}

.dashboard-header small {
    opacity: 0.85;
}

.logout-btn {
    background: #dc2626;
    color: white;
    border: none;
    padding: 9px 15px;
    border-radius: 6px;
}


/* =========================
   DASHBOARD
========================= */

.dashboard-container {
    max-width: 1000px;
    margin: auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.07);
}

.card h2 {
    margin-top: 0;
}


/* =========================
   STATS
========================= */

.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
    margin-bottom: 20px;
}

.stat {
    background: white;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
    box-shadow: 0 3px 10px rgba(0,0,0,0.07);
}

.stat-number {
    font-size: 30px;
    font-weight: bold;
    color: #1e3a8a;
}


/* =========================
   TASK
========================= */

.task {
    border: 1px solid #ddd;
    padding: 16px;
    border-radius: 10px;
    margin-bottom: 12px;
}

.task-top {
    display: flex;
    justify-content: space-between;
    gap: 10px;
}

.task h3 {
    margin: 0 0 6px;
}

.task p {
    margin: 5px 0;
    color: #666;
}


/* =========================
   STATUS
========================= */

.status {
    height: fit-content;
    padding: 6px 10px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: bold;
}

.status-pending {
    background: #fff1bd;
    color: #806000;
}

.status-completed {
    background: #d5f5d5;
    color: #087f23;
}

.status-missing {
    background: #ffdada;
    color: #b00000;
}


/* =========================
   ACTION BUTTONS
========================= */

.action-btn {
    border: none;
    color: white;
    padding: 9px 11px;
    border-radius: 6px;
    margin: 6px 3px 0 0;
    font-size: 12px;
}

.pending-btn {
    background: #d69e00;
}

.completed-btn {
    background: #16852c;
}

.missing-btn {
    background: #c62828;
}

.email-btn {
    background: #2563eb;
}

.delete-btn {
    background: #555;
}


/* =========================
   EMPTY
========================= */

.empty {
    text-align: center;
    color: #777;
    padding: 20px;
}


/* =========================
   MOBILE
========================= */

@media (max-width: 600px) {

    .stats {
        grid-template-columns: 1fr;
    }

    .task-top {
        display: block;
    }

    .dashboard-header {
        padding: 15px;
    }

    .dashboard-header h1 {
        font-size: 21px;
    }

}

</style>

</head>


<body>


<!-- =====================================================
     SIGN IN PAGE
===================================================== -->

<div id="signInPage">

    <div class="header">

        <h1>DARMS</h1>

        <p>
            Digital Academic Requirement Monitoring System
        </p>

    </div>


    <div class="auth-container">

        <div class="auth-card">

            <div class="logo">

                <h1>DARMS</h1>

                <p>
                    Academic Requirement Monitoring System
                </p>

            </div>


            <h2>Sign In</h2>


            <!-- GMAIL LOGIN -->

            <label>
                Gmail Address
            </label>

            <input
                type="email"
                id="loginEmail"
                placeholder="Enter your Gmail address"
                autocomplete="email"
            >


            <!-- PASSWORD -->

            <label>
                Password
            </label>

            <input
                type="password"
                id="loginPassword"
                placeholder="Enter your password"
                autocomplete="current-password"
            >


            <button
                class="primary-btn"
                onclick="signIn()"
            >
                SIGN IN
            </button>


            <p
                id="loginMessage"
                class="message"
            ></p>


            <div class="switch-text">

                Don't have an account?

                <button
                    class="link-btn"
                    onclick="showSignUp()"
                >
                    Create Account
                </button>

            </div>

        </div>

    </div>

</div>



<!-- =====================================================
     CREATE ACCOUNT PAGE
===================================================== -->

<div
    id="signUpPage"
    class="hidden"
>

    <div class="header">

        <h1>DARMS</h1>

        <p>
            Create your DARMS account
        </p>

    </div>


    <div class="auth-container">

        <div class="auth-card">

            <h2>Create Account</h2>


            <label>
                Full Name
            </label>

            <input
                type="text"
                id="registerName"
                placeholder="Enter your full name"
            >


            <label>
                Gmail Address
            </label>

            <input
                type="email"
                id="registerEmail"
                placeholder="example@gmail.com"
            >


            <label>
                Password
            </label>

            <input
                type="password"
                id="registerPassword"
                placeholder="Create a password"
            >


            <label>
                Account Type
            </label>

            <select id="registerRole">

                <option value="student">
                    Student
                </option>

                <option value="teacher">
                    Teacher
                </option>

            </select>


            <button
                class="primary-btn"
                onclick="createAccount()"
            >
                CREATE ACCOUNT
            </button>


            <p
                id="registerMessage"
                class="message"
            ></p>


            <div class="switch-text">

                Already have an account?

                <button
                    class="link-btn"
                    onclick="showSignIn()"
                >
                    Sign In
                </button>

            </div>

        </div>

    </div>

</div>



<!-- =====================================================
     STUDENT DASHBOARD
===================================================== -->

<div
    id="studentDashboard"
    class="hidden"
>

    <div class="dashboard-header">

        <div>

            <h1>DARMS</h1>

            <small>
                Student Dashboard
            </small>

        </div>


        <button
            class="logout-btn"
            onclick="logout()"
        >
            Sign Out
        </button>

    </div>


    <div class="dashboard-container">


        <div class="card">

            <h2>
                Welcome,
                <span id="studentName"></span>!
            </h2>

            <p>
                Check your academic requirements below.
            </p>

        </div>


        <!-- STATISTICS -->

        <div class="stats">

            <div class="stat">

                <div
                    id="pendingCount"
                    class="stat-number"
                >
                    0
                </div>

                Pending

            </div>


            <div class="stat">

                <div
                    id="completedCount"
                    class="stat-number"
                >
                    0
                </div>

                Completed

            </div>


            <div class="stat">

                <div
                    id="missingCount"
                    class="stat-number"
                >
                    0
                </div>

                Missing

            </div>

        </div>


        <!-- STUDENT TASKS -->

        <div class="card">

            <h2>
                📚 My Academic Requirements
            </h2>

            <div id="studentTasks"></div>

        </div>


        <!-- NOTIFICATIONS -->

        <div class="card">

            <h2>
                🔔 Notifications
            </h2>

            <div id="studentNotifications"></div>

        </div>

    </div>

</div>



<!-- =====================================================
     TEACHER DASHBOARD
===================================================== -->

<div
    id="teacherDashboard"
    class="hidden"
>

    <div class="dashboard-header">

        <div>

            <h1>DARMS</h1>

            <small>
                Teacher Dashboard
            </small>

        </div>


        <button
            class="logout-btn"
            onclick="logout()"
        >
            Sign Out
        </button>

    </div>


    <div class="dashboard-container">


        <div class="card">

            <h2>
                Welcome,
                <span id="teacherName"></span>!
            </h2>

            <p>
                Post, monitor, and notify students about academic requirements.
            </p>

        </div>


        <!-- POST REQUIREMENT -->

        <div class="card">

            <h2>
                ➕ Post Academic Requirement
            </h2>


            <label>
                Requirement Name
            </label>

            <input
                type="text"
                id="taskName"
                placeholder="Example: Research Paper"
            >


            <label>
                Due Date
            </label>

            <input
                type="date"
                id="taskDate"
            >


            <label>
                Assign To Student
            </label>

            <select id="taskStudent"></select>


            <button
                class="primary-btn"
                onclick="postTask()"
            >
                POST REQUIREMENT
            </button>


            <p
                id="teacherMessage"
                class="message"
            ></p>

        </div>


        <!-- MONITOR -->

        <div class="card">

            <h2>
                📊 Monitor Student Requirements
            </h2>

            <div id="teacherTasks"></div>

        </div>

    </div>

</div>



<script>

/* =====================================================
   EMAILJS CONFIGURATION
===================================================== */

const EMAILJS_PUBLIC_KEY =
    "GhTn7sqqMexuEADmH";

const EMAILJS_SERVICE_ID =
    "service_xcznfod";

const EMAILJS_TEMPLATE_ID =
    "template_ct9r5g9";


/* INITIALIZE EMAILJS */

emailjs.init({
    publicKey: EMAILJS_PUBLIC_KEY
});


/* =====================================================
   LOCAL DATABASE
===================================================== */

let users =
    JSON.parse(
        localStorage.getItem("darmsUsers")
    ) || [];


let tasks =
    JSON.parse(
        localStorage.getItem("darmsTasks")
    ) || [];


let notifications =
    JSON.parse(
        localStorage.getItem("darmsNotifications")
    ) || [];


let currentUser = null;


/* =====================================================
   SAVE DATA
===================================================== */

function saveData() {

    localStorage.setItem(
        "darmsUsers",
        JSON.stringify(users)
    );

    localStorage.setItem(
        "darmsTasks",
        JSON.stringify(tasks)
    );

    localStorage.setItem(
        "darmsNotifications",
        JSON.stringify(notifications)
    );

}


/* =====================================================
   SHOW SIGN UP
===================================================== */

function showSignUp() {

    document
        .getElementById("signInPage")
        .classList.add("hidden");

    document
        .getElementById("signUpPage")
        .classList.remove("hidden");

    document
        .getElementById("loginMessage")
        .textContent = "";

}


/* =====================================================
   SHOW SIGN IN
===================================================== */

function showSignIn() {

    document
        .getElementById("signUpPage")
        .classList.add("hidden");

    document
        .getElementById("signInPage")
        .classList.remove("hidden");

    document
        .getElementById("registerMessage")
        .textContent = "";

}


/* =====================================================
   CREATE ACCOUNT
===================================================== */

function createAccount() {

    const name =
        document
        .getElementById("registerName")
        .value
        .trim();


    const email =
        document
        .getElementById("registerEmail")
        .value
        .trim()
        .toLowerCase();


    const password =
        document
        .getElementById("registerPassword")
        .value;


    const role =
        document
        .getElementById("registerRole")
        .value;


    const message =
        document
        .getElementById("registerMessage");


    /* CHECK EMPTY */

    if (
        name === "" ||
        email === "" ||
        password === ""
    ) {

        message.textContent =
            "Please complete all fields.";

        message.style.color = "red";

        return;

    }


    /* CHECK GMAIL */

    if (
        !email.endsWith("@gmail.com")
    ) {

        message.textContent =
            "Please use a valid Gmail address.";

        message.style.color = "red";

        return;

    }


    /* CHECK PASSWORD */

    if (
        password.length < 6
    ) {

        message.textContent =
            "Password must contain at least 6 characters.";

        message.style.color = "red";

        return;

    }


    /* CHECK EMAIL */

    const emailExists =
        users.some(
            user =>
            user.email.toLowerCase()
            ===
            email
        );


    if (emailExists) {

        message.textContent =
            "This Gmail address is already registered.";

        message.style.color = "red";

        return;

    }


    /* CREATE USER */

    const newUser = {

        id: Date.now(),

        name: name,

        email: email,

        password: password,

        role: role

    };


    users.push(newUser);


    saveData();


    /* SUCCESS */

    message.textContent =
        "✅ Account created successfully!";

    message.style.color = "green";


    /* CLEAR */

    document
        .getElementById("registerName")
        .value = "";

    document
        .getElementById("registerEmail")
        .value = "";

    document
        .getElementById("registerPassword")
        .value = "";


    /* GO TO LOGIN */

    setTimeout(
        function() {

            showSignIn();

        },
        1200
    );

}


/* =====================================================
   SIGN IN USING GMAIL + PASSWORD
===================================================== */

function signIn() {

    const email =
        document
        .getElementById("loginEmail")
        .value
        .trim()
        .toLowerCase();


    const password =
        document
        .getElementById("loginPassword")
        .value;


    const message =
        document
        .getElementById("loginMessage");


    /* CHECK EMPTY */

    if (
        email === "" ||
        password === ""
    ) {

        message.textContent =
            "Please enter your Gmail and password.";

        message.style.color = "red";

        return;

    }


    /* CHECK GMAIL */

    if (
        !email.endsWith("@gmail.com")
    ) {

        message.textContent =
            "Please enter a valid Gmail address.";

        message.style.color = "red";

        return;

    }


    /* FIND ACCOUNT */

    const user =
        users.find(
            account =>
            account.email.toLowerCase()
            ===
            email
            &&
            account.password
            ===
            password
        );


    /* WRONG LOGIN */

    if (!user) {

        message.textContent =
            "❌ Incorrect Gmail or password.";

        message.style.color = "red";

        return;

    }


    /* LOGIN SUCCESS */

    currentUser = user;


    document
        .getElementById("signInPage")
        .classList.add("hidden");


    /* OPEN CORRECT DASHBOARD */

    if (
        user.role === "student"
    ) {

        openStudentDashboard();

    }

    else {

        openTeacherDashboard();

    }

}


/* =====================================================
   STUDENT DASHBOARD
===================================================== */

function openStudentDashboard() {

    document
        .getElementById("studentDashboard")
        .classList.remove("hidden");


    document
        .getElementById("studentName")
        .textContent =
        currentUser.name;


    renderStudent();

}


/* =====================================================
   TEACHER DASHBOARD
===================================================== */

function openTeacherDashboard() {

    document
        .getElementById("teacherDashboard")
        .classList.remove("hidden");


    document
        .getElementById("teacherName")
        .textContent =
        currentUser.name;


    loadStudents();


    renderTeacher();

}


/* =====================================================
   LOAD STUDENTS
===================================================== */

function loadStudents() {

    const select =
        document
        .getElementById("taskStudent");


    const students =
        users.filter(
            user =>
            user.role === "student"
        );


    select.innerHTML = "";


    if (
        students.length === 0
    ) {

        select.innerHTML =
            `
            <option value="">
                No student accounts yet
            </option>
            `;

        return;

    }


    students.forEach(
        student => {

            const option =
                document.createElement("option");


            option.value =
                student.id;


            option.textContent =
                student.name +
                " - " +
                student.email;


            select.appendChild(option);

        }
    );

}


/* =====================================================
   POST TASK
===================================================== */

function postTask() {

    const name =
        document
        .getElementById("taskName")
        .value
        .trim();


    const date =
        document
        .getElementById("taskDate")
        .value;


    const studentId =
        document
        .getElementById("taskStudent")
        .value;


    const message =
        document
        .getElementById("teacherMessage");


    if (
        name === "" ||
        date === "" ||
        studentId === ""
    ) {

        message.textContent =
            "Please complete all fields.";

        message.style.color = "red";

        return;

    }


    const student =
        users.find(
            user =>
            String(user.id)
            ===
            String(studentId)
        );


    if (!student) {

        message.textContent =
            "Student not found.";

        message.style.color = "red";

        return;

    }


    const newTask = {

        id: Date.now(),

        name: name,

        date: date,

        studentId: student.id,

        studentName: student.name,

        studentEmail: student.email,

        status: "Pending",

        teacherId: currentUser.id

    };


    tasks.push(newTask);


    saveData();


    renderTeacher();


    document
        .getElementById("taskName")
        .value = "";


    document
        .getElementById("taskDate")
        .value = "";


    message.textContent =
        "✅ Requirement posted successfully.";

    message.style.color = "green";

}


/* =====================================================
   TEACHER TASKS
===================================================== */

function renderTeacher() {

    const container =
        document
        .getElementById("teacherTasks");


    const teacherTasks =
        tasks.filter(
            task =>
            task.teacherId
            ===
            currentUser.id
        );


    if (
        teacherTasks.length === 0
    ) {

        container.innerHTML =
            `
            <div class="empty">
                No requirements posted yet.
            </div>
            `;

        return;

    }


    container.innerHTML = "";


    teacherTasks.forEach(
        task => {

            const div =
                document.createElement("div");


            div.className =
                "task";


            div.innerHTML = `

                <div class="task-top">

                    <div>

                        <h3>
                            ${escapeHTML(task.name)}
                        </h3>

                        <p>
                            Student:
                            ${escapeHTML(task.studentName)}
                        </p>

                        <p>
                            Email:
                            ${escapeHTML(task.studentEmail || "")}
                        </p>

                        <p>
                            Due:
                            ${formatDate(task.date)}
                        </p>

                    </div>


                    <span
                        class="status status-${task.status.toLowerCase()}"
                    >
                        ${task.status}
                    </span>

                </div>


                <button
                    class="action-btn pending-btn"
                    onclick="changeStatus(${task.id}, 'Pending')"
                >
                    Pending
                </button>


                <button
                    class="action-btn completed-btn"
                    onclick="changeStatus(${task.id}, 'Completed')"
                >
                    Completed
                </button>


                <button
                    class="action-btn missing-btn"
                    onclick="changeStatus(${task.id}, 'Missing')"
                >
                    Missing
                </button>


                <button
                    class="action-btn email-btn"
                    onclick="notifyStudent(${task.id})"
                >
                    📧 Notify Student
                </button>


                <button
                    class="action-btn delete-btn"
                    onclick="deleteTask(${task.id})"
                >
                    Delete
                </button>

            `;


            container.appendChild(div);

        }
    );

}


/* =====================================================
   CHANGE STATUS
===================================================== */

function changeStatus(
    taskId,
    newStatus
) {

    const task =
        tasks.find(
            item =>
            item.id === taskId
        );


    if (!task) {

        return;

    }


    task.status =
        newStatus;


    saveData();


    renderTeacher();

}


/* =====================================================
   DELETE TASK
===================================================== */

function deleteTask(taskId) {

    const confirmation =
        confirm(
            "Delete this requirement?"
        );


    if (!confirmation) {

        return;

    }


    tasks =
        tasks.filter(
            task =>
            task.id !== taskId
        );


    saveData();


    renderTeacher();

}


/* =====================================================
   NOTIFY STUDENT
===================================================== */

function notifyStudent(taskId) {

    const task =
        tasks.find(
            item =>
            item.id === taskId
        );


    if (!task) {

        alert(
            "Task not found."
        );

        return;

    }


    const student =
        users.find(
            user =>
            user.id === task.studentId
        );


    if (!student) {

        alert(
            "Student account not found."
        );

        return;

    }


    /* ==========================================
       SAVE SYSTEM NOTIFICATION
    ========================================== */

    notifications.push({

        id: Date.now(),

        studentId:
            student.id,

        task:
            task.name,

        status:
            task.status,

        date:
            new Date().toLocaleString()

    });


    saveData();


    /* ==========================================
       EMAILJS PARAMETERS
    ========================================== */

    const templateParams = {

        to_email:
            student.email,

        student_name:
            student.name,

        requirement:
            task.name,

        due_date:
            formatDate(task.date),

        status:
            task.status

    };


    /* ==========================================
       SEND EMAIL
    ========================================== */

    emailjs.send(

        EMAILJS_SERVICE_ID,

        EMAILJS_TEMPLATE_ID,

        templateParams

    )

    .then(
        function(response) {

            console.log(
                "Email successfully sent:",
                response
            );


            alert(
                "✅ Notification sent successfully!\n\n" +
                "Student: " +
                student.name +
                "\nGmail: " +
                student.email
            );

        }
    )

    .catch(
        function(error) {

            console.error(
                "EmailJS Error:",
                error
            );


            alert(
                "⚠️ The notification was saved in DARMS, " +
                "but the email could not be sent.\n\n" +
                "EmailJS Error:\n" +
                (
                    error.text ||
                    error.message ||
                    "Unknown error"
                )
            );

        }
    );

}


/* =====================================================
   STUDENT DASHBOARD
===================================================== */

function renderStudent() {

    const studentTasks =
        tasks.filter(
            task =>
            task.studentId
            ===
            currentUser.id
        );


    const pending =
        studentTasks.filter(
            task =>
            task.status === "Pending"
        ).length;


    const completed =
        studentTasks.filter(
            task =>
            task.status === "Completed"
        ).length;


    const missing =
        studentTasks.filter(
            task =>
            task.status === "Missing"
        ).length;


    document
        .getElementById("pendingCount")
        .textContent =
        pending;


    document
        .getElementById("completedCount")
        .textContent =
        completed;


    document
        .getElementById("missingCount")
        .textContent =
        missing;


    const container =
        document
        .getElementById("studentTasks");


    if (
        studentTasks.length === 0
    ) {

        container.innerHTML =
            `
            <div class="empty">
                You have no academic requirements yet.
            </div>
            `;

    }

    else {

        container.innerHTML = "";


        studentTasks.forEach(
            task => {

                const div =
                    document.createElement("div");


                div.className =
                    "task";


                div.innerHTML = `

                    <div class="task-top">

                        <div>

                            <h3>
                                ${escapeHTML(task.name)}
                            </h3>

                            <p>
                                Due:
                                ${formatDate(task.date)}
                            </p>

                        </div>


                        <span
                            class="status status-${task.status.toLowerCase()}"
                        >
                            ${task.status}
                        </span>

                    </div>

                `;


                container.appendChild(div);

            }
        );

    }


    renderStudentNotifications();

}


/* =====================================================
   STUDENT NOTIFICATIONS
===================================================== */

function renderStudentNotifications() {

    const container =
        document
        .getElementById(
            "studentNotifications"
        );


    const myNotifications =
        notifications.filter(
            notification =>
            notification.studentId
            ===
            currentUser.id
        );


    if (
        myNotifications.length === 0
    ) {

        container.innerHTML =
            `
            <div class="empty">
                No notifications yet.
            </div>
            `;

        return;

    }


    container.innerHTML = "";


    myNotifications
        .slice()
        .reverse()
        .forEach(
            notification => {

                const div =
                    document.createElement("div");


                div.className =
                    "task";


                div.innerHTML = `

                    <h3>
                        🔔
                        ${escapeHTML(notification.task)}
                    </h3>

                    <p>
                        Status:
                        ${escapeHTML(notification.status)}
                    </p>

                    <p>
                        Sent:
                        ${escapeHTML(notification.date)}
                    </p>

                `;


                container.appendChild(div);

            }
        );

}


/* =====================================================
   LOGOUT
===================================================== */

function logout() {

    currentUser = null;


    document
        .getElementById("studentDashboard")
        .classList.add("hidden");


    document
        .getElementById("teacherDashboard")
        .classList.add("hidden");


    document
        .getElementById("signUpPage")
        .classList.add("hidden");


    document
        .getElementById("signInPage")
        .classList.remove("hidden");


    document
        .getElementById("loginEmail")
        .value = "";


    document
        .getElementById("loginPassword")
        .value = "";


    document
        .getElementById("loginMessage")
        .textContent = "";

}


/* =====================================================
   DATE FORMAT
===================================================== */

function formatDate(date) {

    if (!date) {

        return "";

    }


    const d =
        new Date(
            date + "T00:00:00"
        );


    return d.toLocaleDateString(
        "en-US",
        {
            month: "long",
            day: "numeric",
            year: "numeric"
        }
    );

}


/* =====================================================
   BASIC HTML PROTECTION
===================================================== */

function escapeHTML(text) {

    const div =
        document.createElement("div");


    div.textContent =
        text;


    return div.innerHTML;

}


/* =====================================================
   SAVE DATA
===================================================== */

saveData();

</script>

</body>

</html>