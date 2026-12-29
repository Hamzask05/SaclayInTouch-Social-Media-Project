# SaclayInTouch

A social network for university students, with profiles, posts, photos and comments. Course project by a team of two, written in PHP without a framework.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/4af8d7ba-97b6-4dd1-9707-addf1120d062" width="450" alt="User profile page"/><br>Profile</td>
    <td align="center"><img src="https://github.com/user-attachments/assets/2bf53e00-51ef-49ed-8c3d-7903025a6f37" width="450" alt="News feed page"/><br>Feed</td>
  </tr>
</table>

## Features

- **Accounts:** sign up, log in and log out
- **Profiles:** personal page with a profile photo
- **Posts:** text and images, with comments
- **Layout:** Bootstrap pages, with a dark navigation bar

## How it is built

- **Database access:** the `BD` class in `connexionDB.php` opens the MySQL connection and runs the queries for the whole site.
- **Accounts:** `InscriptionDB.php` creates them and `loginDB.php` checks them.
- **Images:** files are stored in a folder, and the database only keeps their path.

## Run it

1. Put the project in the folder of a local PHP and MySQL server, such as XAMPP or WAMP.
2. Create a database named `saclayInTouch_db`. The export of the tables is not in this repository, so create these two:
   - `utilisateurs`: `id`, `userid`, `prenom`, `nom`, `date_de_naissance`, `composante`, `email`, `password`, `url_adress`, `profil_image`
   - `posts`: `id` (auto-increment), `postid`, `userid`, `post`, `image`, `comments`, `likes`, `has_image`, `parent`, `date` (current time by default)
3. Create an empty `Uploads` folder inside `V1.0.0-SaclayInTouch/Profil`.
4. Set your MySQL user and password in `V1.0.0-SaclayInTouch/ConnexionEtInscription/connexionDB.php`.
5. Open `ConnexionEtInscription/connexion.php` in the browser.

## Known limits

This is a learning project, not meant for real users. Passwords are stored as plain text and the queries are not prepared statements. The next steps would be `password_hash()` and prepared queries.

## Authors

Hamza Skali and Mehdi Serraj
