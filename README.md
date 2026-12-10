# 🏨 Hotel Booking Assistant

An automated hotel search and booking enquiry system built using **n8n, JavaScript, Telegram Bot API, and Google Sheets**.

## 📌 Project Overview

The Hotel Booking Assistant is an automation project that allows users to search for hotels and submit booking enquiries through a Telegram chatbot. It automates data retrieval, customer interaction, and booking enquiry storage.

## ✨ Key Features

- 🔍 Automated hotel search by location.
- 🤖 Telegram chatbot with `/find` and `/send` commands.
- 📅 Interactive, step-by-step booking enquiry process.
- 👤 Automated collection of customer and booking details.
- 💾 Google Sheets integration for data storage.
- 🔄 Conversation state management.
- ✅ Automated booking enquiry confirmation.

## 🛠️ Technologies Used

- **n8n** – Workflow automation.
- **JavaScript** – Data processing and workflow logic.
- **Telegram Bot API** – Chatbot communication.
- **Google Sheets** – Database and enquiry management.
- **OpenStreetMap Nominatim** – Location search and geocoding.
- **Overpass API** – Hotel and accommodation data retrieval.
- **HTTP Request** – External API integration.

## ⚙️ How It Works

1. User starts the Telegram bot.
2. User searches for hotels using `/find`.
3. The workflow retrieves and processes hotel information.
4. Hotel search results are sent to Telegram.
5. User starts a booking enquiry using `/send`.
6. The chatbot collects booking details through nine steps.
7. The enquiry is stored in Google Sheets.
8. The user receives a booking enquiry confirmation.

## 📂 Project Structure

- `workflow.json` – Exported n8n workflow.
- `screenshots/` – Project screenshots.
- `README.md` – Project documentation.

## 🎯 Learning Outcomes

This project provided practical experience in workflow automation, API integration, JavaScript, chatbot development, and connecting multiple services.

## 👨‍💻 Project Status

**Completed – Version 1.1**

Built as a practical automation project to explore real-world workflow integration.


## 📸 Project Screenshots

### 1. n8n Workflow
![Workflow Overview](screenshots/Hotel_Booking_Agent_Workflow.png)

### 2. Workflow Execution
![Workflow Execution](screenshots/Hotel_Booking_Agent_Workflow_execution.png)

### 3. Hotel Search Results
![Search Result 1](<screenshots/Hotel_Search_Results(1).png>)

![Search Result 2](<screenshots/Hotel_Search_Results(2).png>)

![Search Result 3](<screenshots/Hotel_Search_Results(3).png>)

### 4. Google Sheets Database
![Database 1](<screenshots/Google_sheets_database(1).png>)

![Database 2](<screenshots/Google_sheets_database(2).png>)

![Database 3](<screenshots/Google_sheets_database(3).png>)

