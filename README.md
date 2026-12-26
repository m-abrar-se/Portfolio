# Muhammad Abrar — Portfolio

A personal portfolio website built with React. It introduces Muhammad Abrar, highlights his skills and selected projects, and provides ways to get in touch.

## Features

- Responsive navigation between the Home, About Me, Skills, Projects, and Contact sections
- Home page with a rotating role title, social links, email and phone shortcuts
- Downloadable CV and copy-email actions
- About section with education, skills, experience, and interests
- Project cards with technology tags and links to source code or demos where available
- Contact form interface

> The contact form currently demonstrates client-side form handling only. It does not send messages to a server or email service.

## Built With

- React 18
- JavaScript, HTML, and CSS
- Create React App (`react-scripts`)
- Font Awesome icons

## Getting Started

### Prerequisites

- Node.js and npm
- Git (optional, for cloning the repository)

### Install and run

1. Clone the repository and enter the project directory:

	```bash
	git clone https://github.com/m-abrar-se/Portfolio.git
	cd Portfolio
	```

2. Install dependencies:

	```bash
	npm install
	```

3. Start the development server:

	```bash
	npm start
	```

The site opens at [http://localhost:3000](http://localhost:3000). The development server reloads when source files change.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the local development server. |
| `npm test` | Runs tests in watch mode. |
| `npm run build` | Creates an optimized production build in `build/`. |
| `npm run eject` | Copies the Create React App configuration into the project. This is a one-way operation and is generally unnecessary. |

## Project Structure

```text
src/
├── App.js                   # Main app and section navigation
├── App.css                  # App-level styles
├── index.js                 # React entry point
└── Components/
	├── ContactUs/           # Contact form
	├── Homepage/            # Landing section, links, and CV download
	├── Introduction/        # Background and education
	├── MyProjects/          # Project list
	├── NavBar/              # Responsive navigation
	├── Project/             # Individual project card
	└── Skills/              # Technical and soft skills
```

## Featured Projects

The portfolio currently includes project entries for:

- **Chatting App** — MERN stack and Socket.IO real-time chat application
- **Simple Blogging** — Node.js, Express, EJS, and MongoDB blogging app
- **Ticket Price Prediction** — Python machine-learning project
- **Online Shopping Site**, **Hangman**, and **Online Booking System** — application projects

Some entries include repository or video links in the Projects section of the site.

## Contact

- GitHub: [m-abrar-se](https://github.com/m-abrar-se)
- LinkedIn: [m-abrar-se](https://www.linkedin.com/in/m-abrar-se/)
- Email: [muhamadabraramjad@gmail.com](mailto:muhamadabraramjad@gmail.com)

## License

No license is currently specified for this repository. Contact the repository owner before reusing its contents.
