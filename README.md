# Laravel Internship Task

This repository contains the submission for the Laravel Internship task, created by **Jawaan Santh** (Roll Number: **5024125**).

The application welcome page has been simplified to a clean, minimal design displaying only the candidate's name and roll number.

## Preview

Here is a screenshot of the completed home page:

![Home Page Preview](image1.png)

## Getting Started

To run this application locally, ensure you have PHP and Composer installed, then follow these steps:

1. Clone this repository to your local machine.
2. Install dependencies:
   ```bash
   composer install
   npm install
   ```
3. Copy the environment configuration and generate the application key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Start the Laravel local development server:
   ```bash
   php artisan serve
   ```
5. Open your browser and navigate to `http://127.0.0.1:8000` to view the page.

## Project Structure

- **View**: Modified page at [welcome.blade.php](resources/views/welcome.blade.php) containing the minimal card interface.
- **Route**: Base route defined in [web.php](routes/web.php) pointing to the welcome view.

## License

This project is open-sourced under the MIT license.
