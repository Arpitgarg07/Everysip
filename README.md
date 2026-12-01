# everysip

everysip is a responsive, branded-cup advertising website that helps businesses promote their identity on custom paper cups. The site presents cup sizes, brand benefits, customer testimonials, FAQs, an account system, and a contact workflow for advertising inquiries.

**Project repository:** [Arpitgarg07/everysip](https://github.com/Arpitgarg07/everysip)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Pages and User Flow](#pages-and-user-flow)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Local Development](#local-development)
- [Database Setup](#database-setup)
- [Running with PHP](#running-with-php)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Customization](#customization)
- [Browser Support](#browser-support)
- [Security Notes](#security-notes)
- [Contributing](#contributing)
- [Contact](#contact)

## Overview

everysip is positioned as an everyday brand-visibility platform. A business supplies its logo and campaign requirements, and its branding can appear on paper cups distributed through cafes, stalls, events, offices, and retail locations.

The repository contains both a static frontend and PHP/MySQL features:

- A polished landing page built with HTML, CSS, JavaScript, and embedded slideshows.
- Small, medium, and large cup-size presentations.
- Separate login and signup experiences.
- PHP-based registration, login, session, and logout handling.
- A PHP contact form that writes submissions to MySQL.
- Responsive navigation and visual sections for services, testimonials, FAQs, and contact information.

## Features

### Branding and marketing

- Custom brand presentation for 8 oz, 12 oz, and 16 oz paper cups.
- Clear sections for brand exposure, quality, market reach, and customer engagement.
- Flip-style cup cards that show size and capacity details.
- Animated/slideshow sections for the main message and About Us content.
- Testimonials for local and commercial customer use cases.
- A downloadable PDF brochure.

### Authentication

- User registration with username, email, and password fields.
- Password hashing with PHP's `password_hash`.
- Login verification with `password_verify`.
- PHP session-based authentication.
- Login-history recording with user ID, IP address, timestamp, and success status.
- Logout support and redirects back to the homepage.

### Contact and inquiries

- First name, last name, email, phone, and message fields.
- Server-side contact submission handling through `process_contact.php`.
- Automatic contact table creation.
- JSON success and error responses.

## Pages and User Flow

| Page or flow | Location | Purpose |
| --- | --- | --- |
| Home | `index.html` | Main landing page, brand overview, cup sizes, testimonials, and contact links |
| Login | `auth/login.html` | Sends login credentials to `user_auth/login.php` |
| Signup | `auth/signup.html` | Sends registration details to `user_auth/register.php` |
| Dashboard | `user_auth/dashboard.php` | PHP dashboard template |
| Contact | `contact-form/index.html` | Advertising inquiry form |
| FAQs | `FAQs/faq.html` | Frequently asked questions |
| Main slideshow | `slideshow-main/simple-animated-slider-with-swiper-js-and-gsap-tweenmax/dist/index.html` | Hero/main promotional slideshow |
| About slideshow | `slideshow-aboutus/index.html` | About Us visual section |

A new user opens the signup page, submits account details to `register.php`, and is redirected to login. A valid login creates a PHP session and redirects the user to `index.html`. Contact submissions are sent to `process_contact.php` and stored in MySQL.

## Project Structure

```text
everysip/
├── index.html                 # Main website landing page
├── script.js                  # Loads slideshow and embedded visual sections
├── style.css                  # Main site styles
├── README.md                  # Project documentation
├── Blue Modern Mockup Merchandise Instagram Post.pdf
├── auth/
│   ├── login.html             # Login interface
│   └── signup.html            # Signup interface
├── user_auth/
│   ├── config.php             # Database connection and table setup
│   ├── login.php              # Login validation and session handling
│   ├── register.php           # User registration
│   ├── dashboard.php          # Dashboard view
│   └── logout.php             # Session logout
├── contact-form/
│   ├── index.html             # Contact form interface
│   ├── process_contact.php    # Contact form database handler
│   ├── script.js              # Contact form behavior
│   └── style.css              # Contact form styles
├── FAQs/
│   ├── faq.html               # FAQ content
│   └── faq.css                # FAQ styles
├── slideshow-main/
│   └── simple-animated-slider-with-swiper-js-and-gsap-tweenmax/
│       └── dist/              # Main hero slideshow
├── slideshow-aboutus/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── coffeemachine/             # Alternate coffee-machine visual
├── preloader/                 # Loading screen assets
└── images/                    # Logos, cup images, product visuals, and brand images
```

## Technology Stack

| Area | Technology |
| --- | --- |
| Structure | HTML5 |
| Styling | CSS3 |
| Client behavior | Vanilla JavaScript |
| Server-side language | PHP |
| Database | MySQL/MariaDB |
| PHP database API | MySQLi |
| Local server | Apache, XAMPP, or compatible PHP stack |
| Static hosting option | GitHub Pages |

There is no package.json, build step, or external JavaScript framework in the project. The source can be served directly without installing npm dependencies.

## Local Development

### Option 1: PHP development server

PHP is required for authentication and contact submissions.

1. Install PHP 8.0 or newer and MySQL/MariaDB.
2. Clone the repository:

   ```bash
   git clone https://github.com/Arpitgarg07/everysip.git
   cd everysip
   ```

3. Start MySQL and update the database credentials in `user_auth/config.php` and `contact-form/process_contact.php` if needed.
4. Start the PHP server from the project root:

   ```bash
   php -S localhost:8000
   ```

5. Open `http://localhost:8000/index.html`.
6. Open `http://localhost:8000/auth/signup.html` to create an account.
7. Open `http://localhost:8000/contact-form/index.html` to test contact submissions.

### Option 2: XAMPP

1. Install XAMPP or another Apache/PHP/MySQL stack.
2. Place the repository inside the web root:

   ```text
   C:\xampp\htdocs\everysip
   ```

   or the equivalent web root on macOS/Linux.
3. Start Apache and MySQL from the XAMPP control panel.
4. Open `http://localhost/everysip/index.html`.

## Database Setup

The PHP configuration creates the `everysip_db` database and required tables automatically when the scripts run.

The authentication setup creates:

- `users`
  - `id`
  - `username`
  - `email`
  - `password`
  - `created_at`
- `login_history`
  - `id`
  - `user_id`
  - `login_time`
  - `ip_address`
  - `success`

The contact handler creates:

- `contact_submissions`
  - `id`
  - `firstname`
  - `lastname`
  - `email`
  - `phone`
  - `message`
  - `submission_date`

To create the database manually, you may also run:

```sql
CREATE DATABASE IF NOT EXISTS everysip_db;
USE everysip_db;
```

The PHP scripts select or create the database automatically when MySQL permissions allow it.

## Running with PHP

The important PHP entry points are:

- `user_auth/register.php`: creates a user and redirects to login.
- `user_auth/login.php`: verifies credentials, creates a session, records login history, and redirects to the home page.
- `user_auth/logout.php`: ends a session.
- `contact-form/process_contact.php`: validates form delivery at the server and inserts contact details into MySQL.

Static hosting can display the HTML, CSS, and JavaScript pages, but it does not execute PHP or provide MySQL. Use Apache/XAMPP or a PHP-compatible hosting provider for authentication and contact form storage.

## Configuration

Both database connection files use MySQLi and currently contain local-development credentials:

```php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "everysip_db";
```

Before deployment, move these credentials to environment variables or a server configuration file and update:

- `user_auth/config.php`
- `contact-form/process_contact.php`

The contact form and footer currently use:

- Email: `Everysip00@gmail.com`
- Location: Sitapura, Jaipur, Rajasthan, 302022
- Phone: `8209132917`, `6377181470`

Update these values in `index.html` and `contact-form/index.html` if they change.

## Deployment

### GitHub Pages

The static portion of the site can be published with GitHub Pages:

1. Open the repository **Settings**.
2. Navigate to **Pages**.
3. Select the `main` branch and the root directory.
4. Save the configuration.

GitHub Pages will serve HTML, CSS, JavaScript, and image assets. It cannot run `login.php`, `register.php`, `logout.php`, or `process_contact.php`.

### PHP hosting

For a complete deployment:

1. Deploy the repository to Apache or another PHP 8-compatible server.
2. Create a MySQL or MariaDB database.
3. Set database credentials through environment variables or protected server configuration.
4. Grant the database user only the permissions the application requires.
5. Enable HTTPS and the PHP MySQLi extension.
6. Test registration, login, logout, login history, and contact submission end to end.

## Customization

- Edit hero, size, testimonial, and service copy in `index.html`.
- Change global colors and layout in `style.css`.
- Replace brand and product assets inside `images/`.
- Update slideshow content in `slideshow-main/` and `slideshow-aboutus/`.
- Update FAQ entries in `FAQs/faq.html`.
- Update contact fields and submission logic in `contact-form/`.
- Update account fields or validation in `user_auth/register.php` and `user_auth/login.php`.
- Replace the brochure PDF with an updated brochure in the repository root.

## Browser Support

The site uses standard HTML5, CSS3, JavaScript, embedded iframes, and MySQLi/PHP on the server. For consistent presentation, use a current release of Chrome, Edge, Firefox, or Safari.

## Security Notes

The current implementation is suitable as a development prototype, but a production deployment should address:

- Moving database secrets out of source files.
- Creating a dedicated, least-privilege MySQL user.
- Adding stronger registration validation and normalized email handling.
- Adding CSRF protection to account and contact forms.
- Adding rate limiting and login-attack protection.
- Configuring secure, HTTP-only PHP session cookies.
- Using HTTPS in production.
- Rotating or disabling exposed credentials.
- Reviewing contact and authentication error output before public deployment.

## Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Keep HTML, PHP, CSS, and JavaScript changes isolated and easy to review.
4. Test static pages in a browser and PHP/database flows on a local server.
5. Submit a pull request describing the behavior, files changed, and test steps.

## Contact

- Email: `Everysip00@gmail.com`
- Phone: `8209132917`, `6377181470`
- Location: Sitapura, Jaipur, Rajasthan, 302022


