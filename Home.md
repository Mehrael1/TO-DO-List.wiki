<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MyDash Pro - Professional Dashboard</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #4361ee;
            --primary-light: #e6f2ff;
            --secondary: #3a0ca3;
            --accent: #f72585;
            --dark: #212529;
            --light: #f8f9fa;
            --gray: #6c757d;
            --success: #4cc9f0;
            --warning: #f8961e;
            --danger: #ef233c;
            --border-radius: 12px;
            --box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08);
            --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #f5f7ff;
            color: var(--dark);
            line-height: 1.6;
            padding: 2rem;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2.5rem;
            animation: fadeIn 0.8s ease-out;
        }

        .header-info h1 {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--secondary);
            margin-bottom: 0.5rem;
        }

        .header-info p {
            color: var(--gray);
            font-size: 0.9rem;
        }

        .header-actions {
            display: flex;
            gap: 1rem;
        }

        .btn {
            padding: 0.75rem 1.5rem;
            border-radius: var(--border-radius);
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background-color: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background-color: var(--secondary);
            transform: translateY(-2px);
            box-shadow: var(--box-shadow);
        }

        .btn-outline {
            background-color: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
        }

        .btn-outline:hover {
            background-color: var(--primary-light);
            transform: translateY(-2px);
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2.5rem;
        }

        .widget {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 1.5rem;
            box-shadow: var(--box-shadow);
            transition: var(--transition);
            cursor: move;
            opacity: 0;
            transform: translateY(20px);
            animation: fadeInUp 0.6s ease-out forwards;
        }

        .widget:nth-child(1) { animation-delay: 0.2s; }
        .widget:nth-child(2) { animation-delay: 0.4s; }
        .widget:nth-child(3) { animation-delay: 0.6s; }

        .widget:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.12);
        }

        .widget-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        }

        .widget-title {
            font-weight: 600;
            font-size: 1.2rem;
            color: var(--secondary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .widget-actions {
            display: flex;
            gap: 0.5rem;
        }

        .widget-action {
            background: none;
            border: none;
            color: var(--gray);
            cursor: pointer;
            transition: var(--transition);
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .widget-action:hover {
            background-color: var(--primary-light);
            color: var(--primary);
        }

        /* Tasks Widget */
        .task-list {
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
        }

        .task-item {
            display: flex;
            align-items: center;
            padding: 0.75rem;
            border-radius: 8px;
            transition: var(--transition);
            animation: fadeIn 0.5s ease-out;
            position: relative;
        }

        .task-item:hover {
            background-color: var(--primary-light);
        }

        .task-checkbox {
            appearance: none;
            width: 20px;
            height: 20px;
            border: 2px solid var(--gray);
            border-radius: 6px;
            margin-right: 1rem;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
        }

        .task-checkbox:checked {
            background-color: var(--success);
            border-color: var(--success);
        }

        .task-checkbox:checked::after {
            content: '\f00c';
            font-family: 'Font Awesome 6 Free';
            font-weight: 900;
            color: white;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 0.7rem;
        }

        .task-text {
            flex: 1;
            font-weight: 500;
        }

        

        .task-due {
            font-size: 0.75rem;
            color: var(--gray);
            margin-left: 1rem;
        }

        .task-priority {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            margin-left: 0.5rem;
        }

        .priority-high { background-color: var(--danger); }
        .priority-medium { background-color: var(--warning); }
        .priority-low { background-color: var(--success); }

        .task-delete {
            margin-left: 0.5rem;
            color: var(--gray);
            cursor: pointer;
            opacity: 0;
            transition: var(--transition);
        }

        .task-item:hover .task-delete {
            opacity: 1;
        }

        .task-delete:hover {
            color: var(--danger);
        }

        /* Task Form */
        .task-form {
            display: none;
            margin-top: 1rem;
            padding: 1rem;
            background-color: var(--light);
            border-radius: 8px;
            animation: fadeIn 0.3s ease-out;
        }

        .task-form.active {
            display: block;
        }

        .task-form input, 
        .task-form select {
            width: 100%;
            padding: 0.5rem;
            margin-bottom: 0.5rem;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-family: 'Inter', sans-serif;
        }

        .task-form-buttons {
            display: flex;
            justify-content: flex-end;
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .task-form-buttons button {
            padding: 0.5rem 1rem;
            border-radius: 6px;
            border: none;
            cursor: pointer;
            font-weight: 500;
            transition: var(--transition);
        }

        .task-form-submit {
            background-color: var(--primary);
            color: white;
        }

        .task-form-submit:hover {
            background-color: var(--secondary);
        }

        .task-form-cancel {
            background-color: transparent;
            color: var(--gray);
        }

        .task-form-cancel:hover {
            background-color: #f0f0f0;
        }

        .task-item.completed {
            position: relative;
            opacity: 0.6;
        }
        
        .task-item.completed::after {
            content: "";
            position: absolute;
            top: 50%;
            left: 0;
            width: 100%;
            height: 2px;
            background-color: var(--gray);
            transform: translateY(-50%);
            z-index: 1;
        }
        

        /* Calendar Widget */
        .calendar {
            width: 100%;
        }

        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .calendar-title {
            font-weight: 600;
            color: var(--secondary);
        }

        .calendar-nav {
            display: flex;
            gap: 0.5rem;
        }

        .calendar-nav-btn {
            background: none;
            border: none;
            color: var(--gray);
            cursor: pointer;
            transition: var(--transition);
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .calendar-nav-btn:hover {
            background-color: var(--primary-light);
            color: var(--primary);
        }

        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 0.5rem;
        }

        .calendar-day {
            text-align: center;
            padding: 0.5rem;
            font-size: 0.8rem;
            font-weight: 600;
            color: var(--gray);
        }

        .calendar-date {
            text-align: center;
            padding: 0.6rem;
            border-radius: 8px;
            font-size: 0.85rem;
            transition: var(--transition);
            position: relative;
        }

        .calendar-date:hover {
            background-color: var(--primary-light);
            color: var(--primary);
            font-weight: 600;
        }

        .calendar-date.today {
            background-color: var(--primary);
            color: white;
            font-weight: 600;
        }

        .calendar-date.event::after {
            content: '';
            position: absolute;
            bottom: 5px;
            left: 50%;
            transform: translateX(-50%);
            width: 5px;
            height: 5px;
            border-radius: 50%;
            background-color: var(--accent);
        }

        /* Notes Widget */
        .note-list {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .note {
            padding: 1rem;
            background-color: var(--light);
            border-radius: 8px;
            transition: var(--transition);
            animation: fadeIn 0.5s ease-out;
            border-left: 4px solid var(--primary);
        }

        .note:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .note-title {
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--secondary);
        }

        .note-meta {
            display: flex;
            justify-content: space-between;
            font-size: 0.75rem;
            color: var(--gray);
            margin-bottom: 0.5rem;
        }

        .note-content {
            font-size: 0.9rem;
            color: var(--dark);
        }

        .note-category {
            display: inline-block;
            padding: 0.2rem 0.5rem;
            background-color: var(--primary-light);
            color: var(--primary);
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 600;
            margin-top: 0.5rem;
        }

        /* Milestones Section */
        .milestones {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 2rem;
            box-shadow: var(--box-shadow);
            margin-top: 2rem;
            opacity: 0;
            transform: translateY(20px);
            animation: fadeInUp 0.6s ease-out 0.8s forwards;
        }

        .section-title {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--secondary);
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .milestone-list {
            display: flex;
            flex-direction: column;
            gap: 1.25rem;
        }

        .milestone-item {
            padding: 1.5rem;
            border-radius: var(--border-radius);
            background-color: var(--light);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .milestone-item:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .milestone-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 100%;
            background-color: var(--primary);
        }

        .milestone-title {
            font-weight: 600;
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
            color: var(--secondary);
        }

        .milestone-content {
            margin-bottom: 1rem;
            color: var(--gray);
        }

        .milestone-meta {
            display: flex;
            justify-content: space-between;
            font-size: 0.9rem;
        }

        .milestone-date {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--gray);
        }

        .milestone-budget {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--success);
            font-weight: 600;
        }

        /* Progress Bar */
        .progress-container {
            width: 100%;
            height: 8px;
            background-color: #e9ecef;
            border-radius: 4px;
            margin: 1rem 0;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            background-color: var(--primary);
            border-radius: 4px;
            transition: width 1s ease-in-out;
            width: 0;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeInUp {
            from { 
                opacity: 0;
                transform: translateY(20px);
            }
            to { 
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        @keyframes slideOut {
            from { 
                opacity: 1;
                transform: translateX(0);
            }
            to { 
                opacity: 0;
                transform: translateX(100%);
            }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            body {
                padding: 1rem;
            }

            header {
                flex-direction: column;
                align-items: flex-start;
                gap: 1rem;
            }

            .header-actions {
                width: 100%;
                justify-content: flex-end;
            }

            .dashboard {
                grid-template-columns: 1fr;
            }
        }

        /* Drag and Drop Styles */
        .widget.dragging {
            opacity: 0.5;
            transform: scale(0.95);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }

        .widget-placeholder {
            border: 2px dashed var(--primary);
            background-color: var(--primary-light);
            opacity: 0.7;
            border-radius: var(--border-radius);
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="header-info">
                <h1>To-Do List</h1>
            </div>
            <div class="header-actions">
                <button class="btn btn-outline">
                    <i class="fas fa-download"></i> Export
                </button>
                <button class="btn btn-primary" id="sendProposal">
                    <i class="fas fa-paper-plane"></i> Send proposal
                </button>
            </div>
        </header>

        <div class="dashboard" id="dashboard">
            <!-- Tasks Widget -->
            <div class="widget" draggable="true">
                <div class="widget-header">
                    <h2 class="widget-title">
                        <i class="fas fa-tasks"></i> Tasks
                    </h2>
                    <div class="widget-actions">
                        <button class="widget-action" id="addTaskBtn" title="Add Task">
                            <i class="fas fa-plus"></i>
                        </button>
                        <button class="widget-action" title="Settings">
                            <i class="fas fa-cog"></i>
                        </button>
                    </div>
                </div>
                <div class="task-list" id="taskList">
                    <div class="task-item">
                        <!-- <input type="checkbox" class="task-checkbox" checked>
                        <span class="task-text"></span>
                        <span class="task-priority priority-high"></span>
                        <span class="task-due"></span>
                        <i class="fas fa-trash-alt task-delete"></i> -->
                    </div>
                    <!-- <div class="task-item">
                        <input type="checkbox" class="task-checkbox">
                        <span class="task-text">Implement responsive layout</span>
                        <span class="task-priority priority-medium"></span>
                        <span class="task-due">Tomorrow</span>
                        <i class="fas fa-trash-alt task-delete"></i>
                    </div>
                    <div class="task-item">
                        <input type="checkbox" class="task-checkbox">
                        <span class="task-text">Add interactive elements</span>
                        <span class="task-priority priority-low"></span>
                        <span class="task-due">20-04</span>
                        <i class="fas fa-trash-alt task-delete"></i>
                    </div>
                    <div class="task-item">
                        <input type="checkbox" class="task-checkbox">
                        <span class="task-text">Test dashboard functionality</span>
                        <span class="task-priority priority-medium"></span>
                        <span class="task-due">22-04</span>
                        <i class="fas fa-trash-alt task-delete"></i>
                    </div> -->
                </div>
                <div class="task-form" id="taskForm">
                    <input type="text" id="taskInput" placeholder="Task description" required>
                    <select id="taskPriority">
                        <option value="low">Low Priority</option>
                        <option value="medium" selected>Medium Priority</option>
                        <option value="high">High Priority</option>
                    </select>
                    <input type="text" id="taskDueDate" placeholder="Due date (e.g., Tomorrow, 20-04)">
                    <div class="task-form-buttons">
                        <button class="task-form-cancel" id="cancelTaskBtn">Cancel</button>
                        <button class="task-form-submit" id="submitTaskBtn">Add Task</button>
                    </div>
                </div>
                <div class="progress-container">
                    <div class="progress-bar" id="taskProgress" style="width: 25%"></div>
                </div>
            </div>

            <!-- Calendar Widget -->
            <div class="widget" draggable="true">
                <div class="widget-header">
                    <h2 class="widget-title">
                        <i class="fas fa-calendar-alt"></i> Calendar
                    </h2>
                    <div class="widget-actions">
                        <button class="widget-action" title="Add Event">
                            <i class="fas fa-plus"></i>
                        </button>
                        <button class="widget-action" title="Settings">
                            <i class="fas fa-cog"></i>
                        </button>
                    </div>
                </div>
                <div class="calendar">
                    <div class="calendar-header">
                        <span class="calendar-title">April 2025</span>
                        <div class="calendar-nav">
                            <button class="calendar-nav-btn">
                                <i class="fas fa-chevron-left"></i>
                            </button>
                            <button class="calendar-nav-btn">
                                <i class="fas fa-chevron-right"></i>
                            </button>
                        </div>
                    </div>
                    <div class="calendar-grid">
                        <div class="calendar-day">Sun</div>
                        <div class="calendar-day">Mon</div>
                        <div class="calendar-day">Tue</div>
                        <div class="calendar-day">Wed</div>
                        <div class="calendar-day">Thu</div>
                        <div class="calendar-day">Fri</div>
                        <div class="calendar-day">Sat</div>
                        
                        <!-- Calendar dates - simplified for demo -->
                        <div class="calendar-date">30</div>
                        <div class="calendar-date">31</div>
                        <div class="calendar-date">1</div>
                        <div class="calendar-date">2</div>
                        <div class="calendar-date">3</div>
                        <div class="calendar-date">4</div>
                        <div class="calendar-date">5</div>
                        
                        <div class="calendar-date">6</div>
                        <div class="calendar-date">7</div>
                        <div class="calendar-date">8</div>
                        <div class="calendar-date">9</div>
                        <div class="calendar-date">10</div>
                        <div class="calendar-date">11</div>
                        <div class="calendar-date">12</div>
                        
                        <div class="calendar-date">13</div>
                        <div class="calendar-date">14</div>
                        <div class="calendar-date">15</div>
                        <div class="calendar-date event">16</div>
                        <div class="calendar-date today">17</div>
                        <div class="calendar-date event">18</div>
                        <div class="calendar-date">19</div>
                    </div>
                </div>
            </div>

            <!-- Notes Widget -->
            <div class="widget" draggable="true">
                <div class="widget-header">
                    <h2 class="widget-title">
                        <i class="fas fa-sticky-note"></i> Recent Notes
                    </h2>
                    <div class="widget-actions">
                        <button class="widget-action" title="Add Note">
                            <i class="fas fa-plus"></i>
                        </button>
                        <button class="widget-action" title="Settings">
                            <i class="fas fa-cog"></i>
                        </button>
                    </div>
                </div>
                <div class="note-list">
                    <div class="note">
                        <div class="note-title">Dashboard Design Ideas</div>
                        <div class="note-meta">
                            <span><i class="far fa-clock"></i> 15-04-2025</span>
                            <span><i class="fas fa-user"></i> John Doe</span>
                        </div>
                        <div class="note-content">Use modern color scheme with modular widgets that can be rearranged. Add smooth animations for better UX.</div>
                        <span class="note-category">Design</span>
                    </div>
                    <div class="note">
                        <div class="note-title">Project Requirements</div>
                        <div class="note-meta">
                            <span><i class="far fa-clock"></i> 14-04-2025</span>
                            <span><i class="fas fa-user"></i> Jane Smith</span>
                        </div>
                        <div class="note-content">Need to include tasks, calendar and notes sections. Make sure it's fully responsive and accessible.</div>
                        <span class="note-category">Requirements</span>
                    </div>
                </div>
            </div>
        </div>

        <div class="milestones">
            <h2 class="section-title">
                <i class="fas fa-flag-checkered"></i> Milestones
            </h2>
            <div class="milestone-list">
                <div class="milestone-item">
                    <h3 class="milestone-title">Project delivery</h3>
                    <p class="milestone-content">To deliver the project as agreed with all requirements met.</p>
                    <div class="milestone-meta">
                        <span class="milestone-date">
                            <i class="far fa-calendar-alt"></i> Deadline: 02-05-2025
                        </span>
                        <span class="milestone-budget">
                            <i class="fas fa-dollar-sign"></i> Client budget: 5 USD
                        </span>
                    </div>
                </div>
            </div>
        </div>
    </div>

   <script>
    document.addEventListener('DOMContentLoaded', function () {
        // Initialize progress bar animation
        setTimeout(() => {
            document.getElementById('taskProgress').style.width = '25%';
        }, 500);
    
        // Task management functionality
        const taskList = document.getElementById('taskList');
        const taskForm = document.getElementById('taskForm');
        const addTaskBtn = document.getElementById('addTaskBtn');
        const cancelTaskBtn = document.getElementById('cancelTaskBtn');
        const submitTaskBtn = document.getElementById('submitTaskBtn');
        const taskInput = document.getElementById('taskInput');
        const taskPriority = document.getElementById('taskPriority');
        const taskDueDate = document.getElementById('taskDueDate');
    
        // Toggle task form visibility
        addTaskBtn.addEventListener('click', function () {
            taskForm.classList.toggle('active');
            if (taskForm.classList.contains('active')) {
                taskInput.focus();
            }
        });
    
        cancelTaskBtn.addEventListener('click', function () {
            taskForm.classList.remove('active');
            taskInput.value = '';
            taskDueDate.value = '';
            taskPriority.value = 'medium';
        });
    
        // Add new task
        submitTaskBtn.addEventListener('click', function () {
            const taskText = taskInput.value.trim();
            const priority = taskPriority.value;
            const dueDate = taskDueDate.value.trim();
    
            if (taskText) {
                addNewTask(taskText, priority, dueDate);
                taskInput.value = '';
                taskDueDate.value = '';
                taskPriority.value = 'medium';
                taskForm.classList.remove('active');
            } else {
                taskInput.focus();
            }
        });
    
        // Allow pressing Enter to submit task
        taskInput.addEventListener('keypress', function (e) {
            if (e.key === 'Enter') {
                submitTaskBtn.click();
            }
        });
    
        function addNewTask(text, priority, dueDate = '') {
            const taskId = Date.now();
            const taskItem = document.createElement('div');
            taskItem.className = 'task-item';
            taskItem.dataset.id = taskId;
    
            taskItem.innerHTML = `
                <input type="checkbox" class="task-checkbox">
                <span class="task-text">${text}</span>
                <span class="task-priority priority-${priority}"></span>
                ${dueDate ? `<span class="task-due">${dueDate}</span>` : ''}
                <i class="fas fa-trash-alt task-delete"></i>
            `;
    
            taskItem.style.opacity = '0';
            taskList.appendChild(taskItem);
    
            // Animate the new task
            setTimeout(() => {
                taskItem.style.opacity = '1';
                taskItem.style.transform = 'translateY(-10px)';
                setTimeout(() => {
                    taskItem.style.transform = 'translateY(0)';
                }, 200);
            }, 10);
    
            // Add event listeners to the new task
            const checkbox = taskItem.querySelector('.task-checkbox');
            const deleteBtn = taskItem.querySelector('.task-delete');
    
            checkbox.addEventListener('change', function () {
                const taskText = this.nextElementSibling;
    
                if (this.checked) {
                    taskText.classList.add('task-completed');
                    taskItem.style.opacity = '0.6';
                    setTimeout(() => {
                        taskItem.style.transform = 'translateX(10px)';
                        setTimeout(() => {
                            taskItem.style.transform = 'translateX(0)';
                        }, 200);
                    }, 100);
                } else {
                    taskText.classList.remove('task-completed');
                    taskItem.style.opacity = '1';
                }
    
                updateProgressBar();
            });
    
            deleteBtn.addEventListener('click', function () {
                taskItem.style.animation = 'slideOut 0.3s forwards';
                setTimeout(() => {
                    taskItem.remove();
                    updateProgressBar();
                }, 300);
            });
    
            updateProgressBar();
        }
    
        // Delete task functionality for existing tasks
        document.querySelectorAll('.task-delete').forEach(btn => {
            btn.addEventListener('click', function () {
                const taskItem = this.closest('.task-item');
                taskItem.style.animation = 'slideOut 0.3s forwards';
                setTimeout(() => {
                    taskItem.remove();
                    updateProgressBar();
                }, 300);
            });
        });
    
        function updateProgressBar() {
            const checkboxes = document.querySelectorAll('.task-checkbox');
            const completedTasks = document.querySelectorAll('.task-checkbox:checked').length;
            const totalTasks = checkboxes.length;
            const progress = totalTasks > 0 ? (completedTasks / totalTasks) * 100 : 0;
    
            document.getElementById('taskProgress').style.width = `${progress}%`;
        }
    
        // Make widgets draggable with improved UX
        const dashboard = document.getElementById('dashboard');
        const widgets = document.querySelectorAll('.widget');
    
        let draggedWidget = null;
        let placeholder = document.createElement('div');
        placeholder.className = 'widget widget-placeholder';
    
        widgets.forEach(widget => {
            widget.addEventListener('dragstart', function (e) {
                draggedWidget = this;
                this.classList.add('dragging');
                e.dataTransfer.effectAllowed = 'move';
                e.dataTransfer.setData('text/html', this.innerHTML);
    
                placeholder.style.height = `${this.offsetHeight}px`;
                placeholder.style.width = `${this.offsetWidth}px`;
            });
    
            widget.addEventListener('dragend', function () {
                this.classList.remove('dragging');
                if (placeholder.parentNode) {
                    placeholder.parentNode.removeChild(placeholder);
                }
                draggedWidget = null;
            });
    
            widget.addEventListener('dragover', function (e) {
                e.preventDefault();
                e.dataTransfer.dropEffect = 'move';
                if (draggedWidget === this) return;
    
                const bounding = this.getBoundingClientRect();
                const offset = bounding.y + bounding.height / 2;
    
                if (e.clientY < offset) {
                    this.parentNode.insertBefore(placeholder, this);
                } else {
                    this.parentNode.insertBefore(placeholder, this.nextSibling);
                }
            });
    
            widget.addEventListener('dragleave', function () {
                if (placeholder.parentNode && this !== draggedWidget) {
                    this.parentNode.removeChild(placeholder);
                }
            });
    
            widget.addEventListener('drop', function (e) {
                e.preventDefault();
                if (placeholder.parentNode) {
                    placeholder.parentNode.removeChild(placeholder);
                }
    
                if (draggedWidget !== this) {
                    const widgetsArray = Array.from(widgets);
                    const draggedIndex = widgetsArray.indexOf(draggedWidget);
                    const targetIndex = widgetsArray.indexOf(this);
    
                    dashboard.removeChild(draggedWidget);
    
                    if (draggedIndex < targetIndex) {
                        dashboard.insertBefore(draggedWidget, this.nextSibling);
                    } else {
                        dashboard.insertBefore(draggedWidget, this);
                    }
    
                    draggedWidget.style.animation = 'pulse 0.5s';
                    setTimeout(() => {
                        draggedWidget.style.animation = '';
                    }, 500);
                }
            });
        });
    
        // Task completion toggle with animation
        document.querySelectorAll('.task-checkbox').forEach(checkbox => {
            checkbox.addEventListener('change', function () {
                const taskItem = this.closest('.task-item');
                const taskText = this.nextElementSibling;
    
                if (this.checked) {
                    taskText.classList.add('task-completed');
                    taskItem.style.opacity = '0.6';
                    setTimeout(() => {
                        taskItem.style.transform = 'translateX(10px)';
                        setTimeout(() => {
                            taskItem.style.transform = 'translateX(0)';
                        }, 200);
                    }, 100);
                } else {
                    taskText.classList.remove('task-completed');
                    taskItem.style.opacity = '1';
                }
    
                updateProgressBar();
            });
        });
    
        // Calendar navigation
        document.querySelectorAll('.calendar-nav-btn').forEach(btn => {
            btn.addEventListener('click', function () {
                const calendarTitle = document.querySelector('.calendar-title');
                if (this.querySelector('.fa-chevron-left')) {
                    calendarTitle.textContent = 'March 2025';
                } else {
                    calendarTitle.textContent = 'April 2025';
                }
    
                this.style.transform = 'scale(1.2)';
                setTimeout(() => {
                    this.style.transform = '';
                }, 300);
            });
        });
    
        // Calendar date click
        document.querySelectorAll('.calendar-date').forEach(date => {
            date.addEventListener('click', function () {
                if (!this.classList.contains('calendar-day')) {
                    document.querySelectorAll('.calendar-date').forEach(d => d.classList.remove('active'));
                    this.classList.add('active');
                    this.style.transform = 'scale(0.95)';
                    setTimeout(() => {
                        this.style.transform = '';
                    }, 300);
                }
            });
        });
    
        // Send proposal button with confirmation
        const sendProposalBtn = document.getElementById('sendProposal');
        sendProposalBtn.addEventListener('click', function () {
            this.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Sending...';
            this.disabled = true;
    
            // Simulate API call
            setTimeout(() => {
                this.innerHTML = '<i class="fas fa-check"></i> Sent!';
    
                setTimeout(() => {
                    this.innerHTML = '<i class="fas fa-paper-plane"></i> Send proposal';
                    this.disabled = false;
    
                    // Show a toast notification
                    const toast = document.createElement('div');
                    toast.style.position = 'fixed';
                    toast.style.bottom = '20px';
                    toast.style.right = '20px';
                    toast.style.backgroundColor = 'var(--success)';
                    toast.style.color = 'white';
                    toast.style.padding = '15px 25px';
                    toast.style.borderRadius = 'var(--border-radius)';
                    toast.style.boxShadow = 'var(--box-shadow)';
                    toast.style.zIndex = '1000';
                    toast.style.transform = 'translateY(100px)';
                    toast.style.opacity = '0';
                    toast.style.transition = 'all 0.3s ease';
                    toast.textContent = 'Proposal sent successfully!';
                    document.body.appendChild(toast);
    
                    requestAnimationFrame(() => {
                        toast.style.transform = 'translateY(0)';
                        toast.style.opacity = '1';
                    });
    
                    setTimeout(() => {
                        toast.style.opacity = '0';
                        toast.style.transform = 'translateY(100px)';
                        setTimeout(() => toast.remove(), 300);
                    }, 3000);
                }, 2000);
            }, 2000);
        });
    });

    checkbox.addEventListener('change', function () {
        const taskItem = this.closest('.task-item');
    
        if (this.checked) {
            taskItem.classList.add('completed');
        } else {
            taskItem.classList.remove('completed');
        }
    
        updateProgressBar();
    });
    
    
   </script>