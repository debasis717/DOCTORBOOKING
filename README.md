# 🏥 DocBook – Doctor Booking System

**DocBook** is a web-based Doctor Booking System developed using the MERN Stack. It provides a centralized platform where patients can search for doctors and book appointments, doctors can manage their availability and appointments, and administrators can manage the overall system.

The main objective of this project is to simplify the doctor appointment process, reduce manual scheduling efforts, and improve appointment management.

## 🚀 Features

### 👤 Patient Panel
- Patient registration and login.
- Search and explore available doctors.
- View doctor availability.
- Book doctor appointments.
- View upcoming and previous appointments.
- Track appointment status.
- Cancel appointments with a reason.
- Accept or reject rescheduling requests.
- Manage profile information.
- Update account password.

### 👨‍⚕️ Doctor Panel
- Secure doctor login.
- Personalized doctor dashboard.
- Manage doctor profile.
- Set weekly availability.
- Schedule unavailable days or time off.
- Pause or resume appointment bookings.
- View upcoming appointments.
- Manage appointment status.
- Mark appointments as completed.
- Generate and export appointment reports.

### 🛡️ Admin Panel
- Secure administrator login.
- Admin dashboard with system statistics.
- Manage patient accounts.
- Manage doctor accounts.
- Activate or deactivate accounts.
- Monitor appointments.
- View overall system information.
- Generate and export system reports.

### 🔐 Security Features
- JWT-based authentication.
- Role-based access control.
- Password hashing using bcryptjs.
- Protected backend routes.
- Separate access for Patients, Doctors, and Administrators.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend build tool |
| JavaScript | Application logic |
| CSS | User interface styling |
| Node.js | Backend runtime |
| Express.js | Backend framework and REST APIs |
| MongoDB Atlas | Cloud database |
| Mongoose | MongoDB object modelling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Git & GitHub | Version control |
| Vercel | Deployment |

## 📂 Project Structure

```text
DOCTORBOOKING/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── README.md
```

*Note: The folder structure above is illustrative. Adjust it to match the actual repository.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/debasis717/DOCTORBOOKING.git
```

### 2. Navigate to the Project

```bash
cd DOCTORBOOKING
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the backend directory.

Add your MongoDB connection string and authentication secret using the variable names expected by your backend code.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

**Important:** Never upload your `.env` file or expose database credentials and secret keys on GitHub.

### 6. Run the Backend

```bash
cd backend
npm run dev
```

### 7. Run the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your browser.

*Note: The commands and environment variable names may need adjustment according to your actual package.json and backend configuration.*

## 🗄️ Database

DocBook uses **MongoDB Atlas** as its cloud database.

MongoDB stores application information, including:
- User accounts
- Doctor information
- Patient information
- Appointment records
- Availability and scheduling information

Mongoose is used for database modelling and interaction.

## 🔄 Application Workflow

1. Patients register or log in.
2. Patients search for doctors.
3. Patients check available appointment slots.
4. Patients select a doctor, date, and time.
5. The appointment is created.
6. Doctors manage appointment requests and schedules.
7. Patients can respond to rescheduling requests.
8. Doctors and administrators can generate appointment reports.

## 🌐 Deployment

The project uses:
- **Frontend and backend hosting:** Vercel
- **Database hosting:** MongoDB Atlas
- **Source code:** GitHub

## 🔗 GitHub Repository

[DocBook – Doctor Booking System](https://github.com/debasis717/DOCTORBOOKING)

## 🎯 Future Enhancements

- Email and in-app notifications.
- Doctor ratings and patient feedback.
- Advanced appointment calendar.
- Multi-hospital support.
- Improved analytics and reporting.
- Multilingual support.

## 👨‍💻 Project Team

Developed as an academic project for the Master of Computer Applications (MCA) programme.

**Brainware University**  
Department of Computational Science  
Academic Session: 2026–2027

### Team Members

1. Partha Pratim Bhukta
2. Anohita Saha
3. Debasis Paul
4. Shreyashi Mahapatra
5. Nabin Gorai
6. Khushi Kumari Gupta

---

⭐ If you find this project useful, consider giving the repository a star!
