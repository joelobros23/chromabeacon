# ChromaBeacon - USQNV0M

![ChromaBeacon Logo Placeholder](https://via.placeholder.com/150/FF6B6B/FFFFFF?text=ChromaBeacon)

Welcome to **ChromaBeacon**, your ultimate destination for discovering, creating, and sharing captivating color palettes and design inspirations. This repository, internally codenamed **USQNV0M**, represents a significant leap forward in our mission to ignite creativity and streamline the design workflow for artists, developers, and enthusiasts worldwide.

---

[![Build Status](https://github.com/chromabeacon/chromabeacon-usqnv0m/actions/workflows/ci.yml/badge.svg)](https://github.com/chromabeacon/chromabeacon-usqnv0m/actions/workflows/ci.yml)
[![Coverage Status](https://coveralls.io/repos/chromabeacon/chromabeacon-usqnv0m/badge.svg?branch=main)](https://coveralls.io/repos/chromabeacon/chromabeacon-usqnv0m)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![Ruby Version](https://img.shields.io/badge/Ruby-3.1.2-brightgreen.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/Rails-7.0.4-blue.svg)](https://rubyonrails.org/)

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [The Vision Behind ChromaBeacon](#the-vision-behind-chromabeacon)
    *   [Why ChromaBeacon - USQNV0M?](#why-chromabeacon---usqnv0m)
    *   [Technical Stack](#technical-stack)
*   [Key Features](#key-features)
    *   [Core Functionality](#core-functionality)
    *   [Community & Collaboration](#community--collaboration)
    *   [Future-Proof Design](#future-proof-design)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Local Development Setup](#local-development-setup)
    *   [Environment Variables](#environment-variables)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
*   [Contributing](#contributing)
    *   [Code of Conduct](#code-of-conduct)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Development Workflow](#development-workflow)
*   [Future Enhancements](#future-enhancements)
*   [License](#license)
*   [Acknowledgements](#acknowledgements)
*   [Contact](#contact)

---

## About the Project

In the vibrant world of design, color is paramount. It dictates mood, communicates messages, and shapes perceptions. Yet, finding the perfect color palette, managing inspirations, and connecting with a like-minded community can often be a fragmented and time-consuming process. **ChromaBeacon** was born from the desire to consolidate these experiences into a seamless, intuitive, and engaging platform.

### The Vision Behind ChromaBeacon

Our vision for ChromaBeacon is to be the definitive 'beacon' for all things color and design. We aim to:

*   **Empower Creativity:** Provide tools and resources that inspire designers, developers, and artists to explore new chromatic horizons.
*   **Foster Community:** Create a thriving ecosystem where users can share their work, offer feedback, and collaborate on projects.
*   **Streamline Workflow:** Offer intuitive features that simplify the process of discovering, saving, and organizing color palettes and inspirations.
*   **Promote Accessibility:** Ensure that the platform is easy to use and navigate for individuals of all skill levels, from seasoned professionals to budding enthusiasts.

ChromaBeacon is more than just a palette generator; it's a social network for color lovers, a repository for visual inspiration, and a launchpad for your next creative endeavor.

### Why ChromaBeacon - USQNV0M?

The codename **USQNV0M** signifies a pivotal development phase for ChromaBeacon. It represents a major architectural overhaul and feature enrichment initiative, focusing specifically on scalability, enhanced user experience, and robust community features. This iteration addresses crucial feedback from our early adopters and lays a solid foundation for future expansions, including advanced AI-driven palette suggestions and richer collaboration tools. It's our internal moniker for "Unlocking Sophisticated Quality, Navigating Visual Opportunities, and Magnifying our Community."

### Technical Stack

ChromaBeacon is built on a robust and modern technology stack, ensuring high performance, scalability, and maintainability.

*   **Backend:** Ruby on Rails 7.0.4
    *   Leveraging Rails' convention-over-configuration for rapid development and maintainable code.
    *   **Authentication:** Devise for comprehensive user authentication and session management.
    *   **Authorization:** Pundit for granular access control and role-based permissions.
    *   **Background Jobs:** Sidekiq (with Redis) for asynchronous processing of tasks like image color extraction, notification delivery, and data synchronization, ensuring a responsive user interface.
    *   **File Storage:** Active Storage (integrated with Cloudinary for production) for efficient handling of user-uploaded images and assets.
    *   **Search:** Ransack for powerful and flexible search functionalities across palettes, users, and tags.
*   **Database:** PostgreSQL 14.x
    *   Chosen for its reliability, advanced features, and strong support for relational data.
*   **Frontend:**
    *   **HTML/CSS:** ERB templates with SCSS for styling, ensuring a clean and modular design.
    *   **JavaScript:** Stimulus.js for light-weight, modern, and performant frontend interactivity, working harmoniously with Hotwire to deliver a snappy experience without a heavy SPA framework.
    *   **Asset Bundling:** esbuild (integrated with Rails 7+) for fast and efficient JavaScript and CSS bundling.
    *   **Responsiveness:** Designed with a mobile-first approach using Flexbox and CSS Grid for seamless adaptation across various devices.
*   **Testing:** RSpec for comprehensive unit, integration, and feature testing, ensuring code quality and application stability.
*   **Code Quality:** RuboCop for enforcing Ruby style guides and best practices.

This combination allows us to deliver a feature-rich application with an excellent user experience, while keeping development agile and efficient.

---

## Key Features

ChromaBeacon - USQNV0M is packed with features designed to inspire and facilitate creative work.

### Core Functionality

*   **Intuitive Palette Creation & Management:**
    *   Effortlessly create new color palettes using a user-friendly color picker or by directly inputting Hex, RGB, or HSL values.
    *   Organize your palettes with descriptive titles, descriptions, and searchable tags.
    *   Edit, update, or delete your palettes at any time.
    *   Preview palettes against various mockups or backgrounds to visualize their impact.
*   **Intelligent Color Extraction from Images:**
    *   Upload an image, and ChromaBeacon will intelligently analyze it to suggest dominant and complementary color palettes, saving you valuable time in color discovery.
*   **Comprehensive Palette Discovery:**
    *   **Advanced Search & Filtering:** Dive deep into our vast collection of community-contributed palettes using powerful search filters. Search by keyword, specific color codes (Hex/RGB/HSL), tags, user, or even color mood (e.g., "vibrant," "pastel," "earthy").
    *   **Curated Collections:** Explore expertly curated collections and trending palettes to spark new ideas.
    *   **Random Palette Generator:** Need a quick burst of inspiration? Our random palette generator provides instant, unique color combinations.
*   **Personalized Dashboards & User Profiles:**
    *   Each user gets a personalized dashboard to manage their created palettes, liked inspirations, and followed users.
    *   Showcase your design aesthetic on your public profile, attracting followers and collaborators.

### Community & Collaboration

*   **Social Interaction:**
    *   **Like & Bookmark:** Save your favorite palettes and inspirations to your personal collection for quick access.
    *   **Comments & Feedback:** Engage with other users by leaving comments, asking questions, and providing constructive feedback on their shared palettes and projects.
    *   **Follow Users:** Connect with designers whose work you admire and stay updated on their latest contributions.
*   **Project Boards (Work-in-Progress):**
    *   Create private or public project boards to gather inspirations, collaborate with teammates, and organize resources specific to a design project. (Planned for a minor update post-USQNV0M launch)
*   **Sharing Capabilities:**
    *   Easily share your favorite palettes or projects directly to social media platforms or via a unique shareable link, expanding your reach and inspiring others.

### Future-Proof Design

*   **Responsive & Accessible:** Built with a focus on responsiveness, ChromaBeacon provides an optimal viewing and interaction experience across desktops, tablets, and mobile devices. We adhere to accessibility standards to ensure inclusivity for all users.
*   **Scalable Architecture:** The USQNV0M architecture is designed for future growth, allowing us to seamlessly integrate new features, handle increased user traffic, and expand our data models without significant refactoring.
*   **API-Ready Foundation:** While not fully public in this iteration, the underlying structure is API-ready, paving the way for third-party integrations and mobile application development in the future.

---

## Getting Started

To get ChromaBeacon - USQNV0M up and running on your local machine, please follow these detailed steps.

### Prerequisites

Ensure you have the following software installed on your system:

*   **Ruby:** Version `3.1.2` or higher.
    *   We recommend using a Ruby version manager like `rbenv` or `RVM` to manage your Ruby versions.
        *   Example with `rbenv`:
            ```bash
            rbenv install 3.1.2
            rbenv global 3.1.2
            ruby -v # Should show 3.1.2
            ```
*   **Rails:** Version `7.0.4` or higher.
    *   Install it via `gem install rails -v 7.0.4`.
*   **PostgreSQL:** Version `14.x` or higher.
    *   Ensure it's running and you have a user with appropriate permissions.
    *   On macOS, you can install via Homebrew: `brew install postgresql`.
    *   On Ubuntu/Debian: `sudo apt-get install postgresql libpq-dev`.
*   **Node.js & Yarn (or npm):** Required for frontend asset bundling (esbuild).
    *   Node.js: `v16.x` or higher.
    *   Yarn: `v1.22.x` or higher (recommended for consistency with `package.json` lock file).
        *   `npm install --global yarn` (if you have npm)
*   **ImageMagick:** Required for Active Storage's image processing (e.g., resizing, color extraction).
    *   On macOS: `brew install imagemagick`
    *   On Ubuntu/Debian: `sudo apt-get install imagemagick libmagickwand-dev`

### Local Development Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/chromabeacon/chromabeacon-usqnv0m.git
    cd chromabeacon-usqnv0m
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```
    This command reads the `Gemfile` and installs all necessary Ruby dependencies.

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    # Or, if you prefer npm:
    # npm install
    ```
    This installs the Node.js packages defined in `package.json`, primarily for esbuild and any Stimulus controllers.

4.  **Database Setup:**
    ChromaBeacon uses PostgreSQL. You'll need to create a database and run migrations.
    ```bash
    rails db:create    # Creates the development and test databases
    rails db:migrate   # Runs all pending migrations to set up the schema
    rails db:seed      # (Optional) Populates the database with initial data (e.g., admin user, sample palettes)
    ```
    *   **Note:** If you encounter issues with `db:create`, ensure your PostgreSQL server is running and your `config/database.yml` is correctly configured for your local PostgreSQL user and password. By default, Rails expects your PostgreSQL user to match your system username.

### Environment Variables

ChromaBeacon relies on several environment variables for sensitive configurations, API keys, and external services. These are typically managed using the `dotenv-rails` gem for local development.

1.  **Create a `.env` file:**
    In the root of your project directory, create a file named `.env`.

2.  **Populate `.env`:**
    Add the following variables. Replace placeholder values with your actual keys and configurations.
    ```env
    # SECRET_KEY_BASE: Required by Rails for session management. Generate a new one with `rails secret`.
    SECRET_KEY_BASE=your_super_secret_key_base_here_generate_with_rails_secret

    # DATABASE_URL: If you need to specify a non-standard DB connection (e.g., custom user/password).
    # Format: postgresql://user:password@host:port/database_name
    # Example: DATABASE_URL=postgresql://myuser:mypassword@localhost:5432/chromabeacon_development

    # CLOUDINARY_URL: For Active Storage in production (optional for local if using disk storage).
    # Format: cloudinary://api_key:api_secret@cloud_name
    # CLOUDINARY_URL=cloudinary://YOUR_API_KEY:YOUR_API_SECRET@YOUR_CLOUD_NAME

    # RAILS_MIN_THREADS: Minimum threads for Puma server (default: 1)
    # RAILS_MAX_THREADS: Maximum threads for Puma server (default: 5)
    # WEB_CONCURRENCY: Number of Puma workers (default: 2)

    # For Mailer/Action Mailer (e.g., Devise confirmation emails, password resets)
    # SMTP_ADDRESS=smtp.mailtrap.io
    # SMTP_PORT=2525
    # SMTP_USERNAME=your_mailtrap_username
    # SMTP_PASSWORD=your_mailtrap_password
    # DEFAULT_FROM_EMAIL=no-reply@chromabeacon.com
    ```
    *   **Generating `SECRET_KEY_BASE`:** Open your terminal in the project root and run `rails secret`. Copy the generated string into your `.env` file.
    *   **Mailtrap/Mailer setup:** For local testing of email functionalities (like user registration confirmations or password resets), it's highly recommended to use a service like Mailtrap.io or set up a local SMTP server.

### Running the Application

1.  **Start the Rails Server:**
    ```bash
    rails server
    # Or for a more production-like setup with multiple processes (if configured):
    # bundle exec puma
    ```
    This will start the Puma web server, typically on `http://localhost:3000`.

2.  **Access the Application:**
    Open your web browser and navigate to `http://localhost:3000`. You should see the ChromaBeacon homepage.

### Running Tests

It's crucial to run tests to ensure that changes do not introduce regressions and that new features behave as expected.

1.  **Run All Tests:**
    ```bash
    bundle exec rspec
    ```

2.  **Run Specific Test Files:**
    ```bash
    bundle exec rspec spec/models/palette_spec.rb
    ```

3.  **Run Tests for a Specific Line:**
    ```bash
    bundle exec rspec spec/controllers/palettes_controller_spec.rb:42
    ```

We strive for high test coverage, and all contributions are expected to include appropriate tests.

---

## Contributing

We wholeheartedly welcome contributions from the community! Whether you're fixing a bug, adding a new feature, improving documentation, or refining the UI, your efforts help make ChromaBeacon - USQNV0M better for everyone.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms. We are committed to fostering an inclusive and welcoming environment for all contributors.

### How to Contribute

The contribution process is designed to be straightforward:

1.  **Fork the Repository:** Start by forking the `chromabeacon-usqnv0m` repository to your GitHub account.

2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/YOUR_GITHUB_USERNAME/chromabeacon-usqnv0m.git
    cd chromabeacon-usqnv0m
    ```

3.  **Create a New Branch:**
    Before making any changes, create a new branch for your feature or bug fix. Use a descriptive name.
    ```bash
    git checkout -b feature/my-awesome-feature
    # Or:
    # git checkout -b bugfix/fix-palette-search
    ```

4.  **Make Your Changes:**
    *   Implement your feature or bug fix.
    *   Write or update tests to cover your changes.
    *   Ensure your code adheres to our style guidelines (run `bundle exec rubocop`).
    *   Run all tests (`bundle exec rspec`) to ensure everything is still passing.

5.  **Commit Your Changes:**
    Write clear, concise, and descriptive commit messages. Follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification if possible (e.g., `feat: add user profile editing`, `fix: correct palette deletion bug`).
    ```bash
    git add .
    git commit -m "feat: implement dazzling new color picker UI"
    ```

6.  **Push to Your Fork:**
    ```bash
    git push origin feature/my-awesome-feature
    ```

7.  **Create a Pull Request (PR):**
    *   Go to the original `chromabeacon-usqnv0m` repository on GitHub.
    *   You should see a prompt to create a new Pull Request from your recently pushed branch.
    *   Provide a detailed description of your changes, including:
        *   What problem does this PR solve?
        *   How were the changes implemented?
        *   Any relevant screenshots or GIFs for UI changes.
        *   Mention any related issues (e.g., `Closes #123`).
    *   Request a review from one of the maintainers.

### Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please open a new issue on our [GitHub Issues](https://github.com/chromabeacon/chromabeacon-usqnv0m/issues) page. Include:
    *   A clear, concise title.
    *   Steps to reproduce the bug.
    *   Expected behavior.
    *   Actual behavior.
    *   Screenshots or error messages, if applicable.
    *   Your operating system and browser versions.
*   **Feature Requests:** Have a brilliant idea to improve ChromaBeacon? We'd love to hear it! Open a new issue with the label `feature request` and describe your idea in detail, explaining its benefits and potential use cases.

### Development Workflow

For a smooth development experience, consider the following:

*   **Branching Strategy:** We use a `main` branch for production-ready code. All development happens on feature/bugfix branches, which are then merged into `main` via PRs.
*   **Code Review:** All Pull Requests require at least one approval from a maintainer before merging. This ensures code quality, consistency, and knowledge sharing.
*   **Testing:** New features and bug fixes must be accompanied by appropriate tests (unit, integration, feature). CI/CD pipelines will run these tests automatically.
*   **RuboCop:** We enforce code style using RuboCop. Please run `bundle exec rubocop -a` before committing to auto-correct stylistic issues.

---

## Future Enhancements

ChromaBeacon is a living project, and we have an exciting roadmap ahead. Some planned future enhancements include:

*   **Advanced AI-Powered Palette Generation:** Implementing machine learning models to suggest palettes based on user preferences, trends, or specific design goals.
*   **Mobile Application:** Dedicated iOS and Android apps for on-the-go inspiration and palette management.
*   **Public API:** A robust API to allow external developers to integrate ChromaBeacon's data and features into their own applications.
*   **Real-time Collaboration:** Enhancing Project Boards with real-time editing and communication tools.
*   **Accessibility Improvements:** Continuous efforts to meet WCAG 2.1 AA standards and beyond.
*   **Localization:** Support for multiple languages to serve a global community.
*   **Dark Mode:** A highly requested feature for an improved viewing experience in low-light environments.

---

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

---

## Acknowledgements

We extend our sincere gratitude to:

*   The Ruby on Rails core team and community for providing such an incredible framework.
*   The developers of all the open-source gems and libraries that make ChromaBeacon possible.
*   Our early adopters and community members who provided invaluable feedback and encouragement.
*   Everyone who contributes to the open-source ecosystem.

Made with ❤️ by the ChromaBeacon Team.

---

## Contact

Have questions, feedback, or just want to say hello?

*   **Project Maintainers:** [Your Name/Team Email Address] (e.g., `support@chromabeacon.com`)
*   **GitHub Issues:** [https://github.com/chromabeacon/chromabeacon-usqnv0m/issues](https://github.com/chromabeacon/chromabeacon-usqnv0m/issues)

Follow us on social media for updates (links TBD).

Thank you for exploring ChromaBeacon - USQNV0M. We hope it sparks your next big idea!