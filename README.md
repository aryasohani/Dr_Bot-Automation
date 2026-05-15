# 🏥 Doctor Appointment Booking Bot — n8n Automation

## 📌 Project Overview

This project is a fully automated **WhatsApp-based Doctor Appointment Booking System** built using n8n, WhatsApp Cloud API, Google Sheets, and AI-powered intent detection.

The automation allows patients to:

* 📅 Book doctor appointments directly from WhatsApp
* 🔍 Check upcoming bookings
* 🔄 Reschedule appointments
* ❌ Cancel bookings
* 💳 Select payment methods
* 🤖 Interact naturally in Hindi, English, or Hinglish

The workflow is designed to provide a smooth and intelligent patient experience without requiring manual staff intervention.

---

# 🚀 Features

## ✅ Smart WhatsApp Chatbot

Patients can communicate with the clinic directly through WhatsApp.

The bot supports:

* English
* Hindi
* Hinglish

Example:

* “Hi”
* “Doctor appointment chahiye”
* “Booking cancel karni hai”

---

## ✅ AI-Based Intent Detection

The workflow uses an AI model to detect user intent automatically.

It identifies actions like:

* Greeting
* New Booking
* Upcoming Booking
* Reschedule
* Cancel Appointment

This creates a more human-like conversational experience.

---

## ✅ Automated Appointment Booking

The system:

1. Collects patient details
2. Checks doctor availability
3. Displays available dates
4. Displays available time slots
5. Confirms booking
6. Saves data automatically

---

## ✅ Real-Time Slot Management

The workflow dynamically checks available slots from Google Sheets.

Blocked or unavailable slots are automatically hidden from patients.

---

## ✅ Payment Selection

Patients can choose:

* 💳 Online Payment
* 🏥 Pay at Clinic

---

## ✅ Appointment Management

Patients can:

* View upcoming appointments
* Reschedule bookings
* Cancel bookings

All actions happen automatically through WhatsApp.

---

# 🛠️ Technologies Used

| Technology          | Purpose                  |
| ------------------- | ------------------------ |
| n8n                 | Workflow automation      |
| WhatsApp Cloud API  | Messaging system         |
| Google Sheets       | Database storage         |
| OpenAI / OpenRouter | AI intent classification |
| JavaScript          | Custom logic             |
| HTTP APIs           | WhatsApp communication   |

---

# 📂 Workflow Architecture

## 1️⃣ WhatsApp Trigger

The workflow starts whenever a user sends a message on WhatsApp.

The trigger captures:

* User phone number
* Message text
* Interactive replies
* Flow responses

---

## 2️⃣ Message Processing

A JavaScript node extracts:

* Message type
* User details
* Interactive button responses
* List selections

This standardizes the data for further processing.

---

## 3️⃣ Intent Detection

The workflow checks whether the user:

* Wants to book
* Wants to cancel
* Wants to reschedule
* Needs help

AI is used for intelligent classification.

---

## 4️⃣ Booking Form

The patient receives a WhatsApp Flow form asking for:

* Patient Name
* Symptoms / Reason for Visit

---

## 5️⃣ Booking ID Generation

A unique booking ID is generated automatically.

Example:

```text
CP-633379-1774512005123
```

---

## 6️⃣ Save Booking Data

Patient details are stored in Google Sheets.

Stored data includes:

* Booking ID
* Patient Name
* Phone Number
* Date
* Time
* Symptoms
* Payment Status
* Booking Status

---

## 7️⃣ Available Date Detection

The workflow checks:

* Holidays
* Unavailable dates
* Blocked slots

Only valid dates are shown to the patient.

---

## 8️⃣ Slot Selection

Available slots are displayed dynamically.

Example:

* 🌅 Morning Slots
* 🌇 Afternoon Slots

---

## 9️⃣ Booking Confirmation

The patient receives:

* Booking ID
* Appointment Date
* Time Slot
* Symptoms

Then confirms the booking.

---

## 🔟 Payment Method Selection

Patients choose:

* Online Payment
* Pay at Clinic

---

## 1️⃣1️⃣ Reschedule & Cancel

Patients can:

* Modify existing appointments
* Cancel bookings directly from WhatsApp

---

# 📊 Google Sheets Structure

## Sheet 1 — Booking Database

| Column         | Description           |
| -------------- | --------------------- |
| Booking_ID     | Unique appointment ID |
| Name           | Patient name          |
| Phone          | Mobile number         |
| Date           | Appointment date      |
| Time           | Appointment time      |
| Reason         | Symptoms/problem      |
| Payment_Mode   | Online/Offline        |
| Payment_Status | Paid/Pending          |
| Status         | Confirmed/Cancelled   |
| Booked_At      | Timestamp             |

---

## Sheet 2 — Slot Availability

| Column        | Description       |
| ------------- | ----------------- |
| Date          | Appointment date  |
| Status        | Available/Holiday |
| Blocked_Slots | Reserved slots    |

---

# 🤖 AI Logic

The workflow uses AI to understand user messages naturally.

Example mappings:

| User Message                 | Detected Intent  |
| ---------------------------- | ---------------- |
| “Hi”                         | Greeting         |
| “Appointment book karna hai” | New Booking      |
| “Meri booking dikhao”        | Upcoming Booking |
| “Date change karni hai”      | Reschedule       |
| “Cancel my appointment”      | Cancel           |

---

# 🔐 Error Handling

The workflow includes:

* Invalid input handling
* Fallback responses
* No slot availability messages
* Dynamic validation

Example:

```text
Sorry, no appointments are available for the next 6 days.
```

---

# 📱 User Flow

```text
Patient sends WhatsApp message
        ↓
Bot greets patient
        ↓
Patient selects booking option
        ↓
Bot collects details
        ↓
Available dates shown
        ↓
Patient selects slot
        ↓
Booking confirmation
        ↓
Payment selection
        ↓
Appointment booked successfully
```

---

# 🎯 Benefits of This Automation

## For Patients

* Easy booking through WhatsApp
* No waiting on calls
* 24/7 availability
* Fast appointment confirmation

## For Clinics

* Reduced manual work
* Better appointment management
* Automated scheduling
* Improved patient experience

---

# 🔮 Future Improvements

Possible future enhancements:

* Razorpay integration
* Doctor-wise booking
* SMS reminders
* Email confirmations
* AI health assistant
* Multi-language support
* Admin dashboard
* Calendar integration

---

# 📌 Conclusion

This project demonstrates how powerful automation tools like n8n can be used to build intelligent healthcare solutions.

The system automates the entire appointment lifecycle:

* Booking
* Slot management
* Confirmation
* Payments
* Rescheduling
* Cancellation

By combining WhatsApp automation, AI intent recognition, and Google Sheets integration, the workflow creates a smart, scalable, and user-friendly clinic management solution.
