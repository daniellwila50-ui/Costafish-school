<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>St. Costafish Primary School | Registration</title>
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; margin: 0; padding: 0; background-color: #f4f4f9; color: #333; }
        header { background: #004a99; color: white; padding: 2rem; text-align: center; }
        .container { width: 80%; margin: auto; overflow: hidden; padding: 20px; }
        .section { background: white; padding: 20px; margin-bottom: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        h2 { color: #004a99; border-bottom: 2px solid #eee; padding-bottom: 10px; }
        
        /* Form Styling */
        form { display: grid; gap: 15px; }
        input, select, textarea { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; }
        button { background: #28a745; color: white; padding: 10px 20px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; }
        button:hover { background: #218838; }

        /* Rules List */
        .rules-list { columns: 2; -webkit-columns: 2; -moz-columns: 2; }
        li { margin-bottom: 8px; }
        
        footer { text-align: center; padding: 20px; background: #333; color: white; margin-top: 20px; }
    </style>
</head>
<body>

<header>
    <h1>St. Costafish Primary School</h1>
    <p>Owned by: <strong>Daniel Lwila</strong></p>
    <p><em>"Excellence in Early Education"</em></p>
</header>

<div class="container">
    
    <div class="section">
        <h2>Welcome to St. Costafish</h2>
        <p>St. Costafish Primary School is dedicated to nurturing young minds under the visionary leadership of Daniel Lwila. We provide a safe, disciplined, and engaging environment where every child can flourish academically and socially.</p>
    </div>

    <div class="section">
        <h2>Online Student Registration</h2>
        <form action="#">
            <div>
                <label>Student Full Name:</label>
                <input type="text" placeholder="Enter student's name" required>
            </div>
            <div>
                <label>Date of Birth:</label>
                <input type="date" required>
            </div>
            <div>
                <label>Grade/Class Applying For:</label>
                <select>
                    <option>Kindergarten</option>
                    <option>Grade 1</option>
                    <option>Grade 2</option>
                    <option>Grade 3</option>
                    <option>Grade 4</option>
                    <option>Grade 5</option>
                    <option>Grade 6</option>
                </select>
            </div>
            <div>
                <label>Parent/Guardian Name:</label>
                <input type="text" placeholder="Full Name" required>
            </div>
            <div>
                <label>Contact Email:</label>
                <input type="email" placeholder="Email Address" required>
            </div>
            <div>
                <label>Phone Number:</label>
                <input type="tel" placeholder="Phone Number" required>
            </div>
            <button type="submit">Submit Registration</button>
        </form>
    </div>

    <div class="section">
        <h2>School Rules & Regulations</h2>
        <ol class="rules-list">
            <li>Punctuality: Students must arrive by 7:45 AM.</li>
            <li>Uniform: Students must wear the full, clean school uniform daily.</li>
            <li>Respect: Treat all teachers, staff, and fellow students with kindness.</li>
            <li>Attendance: Daily attendance is mandatory unless a medical note is provided.</li>
            <li>Preparation: Bring all necessary books and stationery to class.</li>
            <li>Language: Use polite and appropriate language at all times.</li>
            <li>Property: Respect school property and the belongings of others.</li>
            <li>Safety: No running in the hallways or classrooms.</li>
            <li>Cleanliness: Do not litter; keep the campus clean.</li>
            <li>Devices: Mobile phones are not allowed unless permitted by a teacher.</li>
            <li>Honesty: Cheating and plagiarism are strictly prohibited.</li>
            <li>Bullying: We have a zero-tolerance policy for bullying.</li>
            <li>Focus: Listen attentively during lessons and follow instructions.</li>
            <li>Play: Stay within designated play areas during recess.</li>
            <li>Homework: Complete and submit all assignments on time.</li>
            <li>Hygiene: Maintain high standards of personal hygiene.</li>
            <li>Food: Eat only in designated dining areas.</li>
            <li>Safety: Do not leave the school premises without authorized permission.</li>
            <li>Participation: Engage actively in school events and sports.</li>
            <li>Pride: Represent St. Costafish with dignity at all times.</li>
        </ol>
    </div>

</div>

<footer>
    <p>Prepared by: <strong>Costafish</strong></p>
    <p>&copy; 2026 St. Costafish Primary School. All Rights Reserved.</p>
</footer>

</body>
</html>
