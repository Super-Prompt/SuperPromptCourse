# Super Prompt - Build, Automate & Monetize AI Systems

A landing page and course enrollment website for learning to build AI systems that generate automated income.

## 🌐 Live Website

Visit the live website at: [superprompt.edisontkp.com](https://superprompt.edisontkp.com)

## 📋 About

Super Prompt is a comprehensive course offering that teaches users how to:
- Build AI systems that earn while you sleep
- Automate AI workflows into income-generating systems
- Implement practical AI solutions

### What's Included

The course bundle includes:
- **Complete Playbook**: Step-by-step guide to building AI systems
- **Automation Toolkit**: Tools and resources for AI workflow automation
- **AI Website Bundle**: Ready-to-use templates and components

**Enrollment Price**: RM1,111

## 🚀 Getting Started

### Prerequisites

- Node.js installed on your system
- npm (comes with Node.js)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Super-Prompt/SuperPromptCourse.git
cd SuperPromptCourse
```

2. Install dependencies:
```bash
npm install
```

### Running the Development Server

Start the local development server:

```bash
npm start
```

The website will be available at `http://localhost:8000`

## 📁 Project Structure

```
SuperPromptCourse/
├── index.html          # Main HTML entry point
├── assets/             # Compiled CSS and JavaScript bundles
│   ├── index-*.css    # Stylesheet bundle
│   └── index-*.js     # JavaScript bundle
├── proxy.js            # Express server with Spark API proxy
├── package.json        # Node.js dependencies and scripts
├── CNAME              # Custom domain configuration
└── README.md          # This file
```

## 🛠️ Technical Details

### Built With

- **Frontend**: React (bundled)
- **Backend**: Express.js server
- **Payment Integration**: Stripe
- **Hosting**: GitHub Pages
- **Custom Domain**: superprompt.edisontkp.com

### Server Features

The `proxy.js` file provides:
- Static file serving for the website
- Spark API proxy endpoints for:
  - Key-value storage (`/_spark/kv`)
  - LLM integration (`/_spark/llm`)
  - User management (`/_spark/user`)
  - Status tracking (`/_spark/status`)

### Environment Variables

The server can be configured using these environment variables:

- `PORT` - Server port (default: 8000)
- `GITHUB_TOKEN` - GitHub API token for Spark integration
- `GITHUB_API_URL` - GitHub API URL (default: https://api.github.com)
- `GITHUB_RUNTIME_PERMANENT_NAME` - Runtime identifier
- `CODESPACE_NAME` - Codespace identifier

## 🚢 Deployment

This website is automatically deployed to GitHub Pages. Any commits to the main branch will trigger a deployment.

### GitHub Pages Configuration

- The site is served from the root directory
- Custom domain: `superprompt.edisontkp.com`
- CNAME file configures the custom domain

## 📝 License

MIT License

## 👥 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For more information about the Super Prompt course, visit [superprompt.edisontkp.com](https://superprompt.edisontkp.com)