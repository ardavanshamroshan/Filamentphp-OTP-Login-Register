<div align="center">
  <img src=".github/readme/banner.png" alt="Filament OTP Login" width="100%">
</div>

# Filament OTP login and registration

> **Postponed** · Development is on hold. This example remains public for reference.

A Laravel 11 application exploring one-time passwords for sign-in and registration in a Filament panel. The repository contains the full application and its [Composer dependencies](composer.json).

## Follow the panel flow

Read the project in this order. You can inspect the example without starting a server or sending a code.

| Step | Where to look | What to follow |
| --- | --- | --- |
| 1 | [Admin panel provider](app/Providers/Filament/AdminPanelProvider.php) | Find the panel’s authentication pages. |
| 2 | [Login](app/Filament/Pages/Auth/Login.php) and [registration](app/Filament/Pages/Auth/OtpRegister.php) | Compare the two user journeys. |
| 3 | [Input component](app/Forms/Components/OtpInput.php) and [Blade template](resources/views/forms/components/otp-input.blade.php) | Match the field to its rendered input. |
| 4 | [OTP service](app/Services/OTPService.php) and [model](app/Models/Otp.php) | Identify which responsibilities live outside the pages. |

To check the PHP syntax of the two page classes from a local checkout, run the following.

```bash
php -l app/Filament/Pages/Auth/Login.php
php -l app/Filament/Pages/Auth/OtpRegister.php
```

These checks only parse the files. Treat this application as a learning example.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
