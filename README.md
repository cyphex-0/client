
# MediQueue - Tutor Booking System (Client)

  

MediQueue is a modern, responsive tutor booking web application. It empowers students to register, browse available expert tutors, and seamlessly book online learning sessions without worrying about time slot conflicts. This repository contains the frontend client for the MediQueue platform.

 

  

## ✨ Key Features

  

-  **Seamless Tutor Booking**: Browse available tutors and easily book sessions. The automated slot-management system prevents double-booking.

-  **Secure Authentication**: Robust authentication flow using Firebase (Google Social Login) and JWT-based session management.

-  **Dynamic Dashboards**:

-  **Student Dashboard**: Manage and track all your booked sessions.

-  **Tutor Dashboard**: Create, update, and manage your tutor profiles and availability.

-  **Advanced Search & Filtering**: Find the perfect tutor quickly using case-insensitive search by name or by filtering through registration dates.

-  **Modern & Responsive UI**: A fully responsive design featuring a beautiful Light/Dark mode toggle, smooth animations, and interactive notifications.

-  **Protected Routing**: Secure private routes that ensure only authenticated users can access sensitive dashboards and booking functionality.

  

## 🛠️ Technology Stack

  

-  **Framework**: React 19, Vite

-  **Styling & UI**: Tailwind CSS, shadcn/ui, Framer Motion, clsx, tailwind-merge

-  **Routing**: React Router DOM v7

-  **Authentication**: Firebase Authentication

-  **State & Data Fetching**: Axios, React Hooks

-  **Date Formatting**: date-fns, react-day-picker

-  **Notifications**: React Hot Toast

  

## 🚀 Getting Started

  

### Prerequisites

Make sure you have Node.js and npm installed on your machine.

  

### Installation

  

1. Clone the repository:

```bash

git clone <repository-url>

```

2. Navigate to the client directory:

```bash

cd client

```

3. Install dependencies:

```bash

npm install

```

4. Create a `.env.local` file in the root of the `client` directory and configure your environment variables (refer to `.env.example`).

5. Start the development server:

```bash

npm run dev

```