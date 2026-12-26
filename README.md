# Travel Board

A photo-based travel community board with infinite scroll.

Built by a team of two, Nov to Dec 2019. We each built the whole thing, reviewed each other's code and merged the two versions.

## Features

- Posts with images and file attachments, and a cover image for the list
- Thumbnails created on upload
- Comments
- Login with remember-me

## Tech

- Spring, Spring Security, MyBatis, MySQL, Gradle
- Handlebars, Bootstrap, JavaScript

## Problems we solved

- Posts showed up twice when someone added a new one during scrolling. We changed the query to load from the last post number instead of by page.
- Uploaded files with the same name clashed. We gave each file a UUID and stored files in folders by date.
- Files from unfinished posts piled up. A scheduled job now deletes files that are not in the database.
