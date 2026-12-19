# CampusMate – AI Student Helpdesk

CampusMate is a responsive, browser-based student support chatbot designed to answer common college-related questions about admissions, scholarships, fee payments, examinations, hostel facilities, and contacting support.

## Features

- Interactive chat interface
- Predefined FAQ knowledge base
- Quick topic buttons
- Scholarship, admissions, fees, examinations, and hostel guidance
- Human-support redirection
- Responsive layout for desktop and mobile devices
- No external libraries or backend required
- Runs entirely in the browser

## How to Run

1. Save the HTML code as `index.html`.
2. Open `index.html` in any modern web browser.
3. Type a question or select one of the suggested topics.

## How It Works

CampusMate matches the user's question against predefined keywords in the JavaScript knowledge base. If a matching keyword is found, the related response is displayed. If no match is found, the chatbot provides a fallback message directing the user to contact the college helpdesk.

## Main Technologies

- HTML5
- CSS3
- JavaScript
- Responsive design
- Browser-based DOM manipulation

## Customization

To customize the chatbot, edit the `knowledgeBase` array in the JavaScript section. You can:

- Add new topics and keywords
- Update existing answers
- Replace sample responses with verified college information
- Add official phone numbers, email addresses, portals, and deadlines
- Modify the colors, layout, and branding in the CSS section

## Important Note

This is a demo application using sample FAQ responses. Before deploying it for real students, replace all sample details with accurate and verified information from the relevant college or university.

Do not enter passwords, OTPs, payment details, card PINs, or private student information into the chat.

## License

This project is provided for educational and demonstration purposes.
