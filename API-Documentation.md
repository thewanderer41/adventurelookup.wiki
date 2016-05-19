# API Documentation

This is a preliminary proposal based on http://pastebin.com/5quWjita and is intended as a starting point for discussion and initial development.

## User types

- **Visitor**: A person that is not logged in and is simply browsing the page.
- **User**: A person that has created a user and logged in. No special requirements or pre-approval.
- **Administrator**: A user with special rights that allow for user administration, editing adventures, comments, etc.

> Question: Should we have moderators or other user levels between *User* and *Administrator*?

## Endpoints

All endpoints follow the guidelines for a semantic web, with a verb (*GET, POST, PUT, DELETE*) and a URL. *GET* and *PUT* requests are idempotent (meaning they can be repeated with the same result) while *POST* and *DELETE* are not.

### Basic pages

| Method | Endpoint                        | Function        | Authorization |
|--------|---------------------------------|-----------------|---------------|
| GET    | /                               | Home            | Visitor       |
| GET    | /manage                         | Admin Panel     | Administrator |
| POST   | /login                          | Login action    | User          |
| POST   | /logout                         | Logout action   | User          |

### Adventures

| Method | Endpoint                        | Function          | Authorization |
|--------|---------------------------------|-------------------|---------------|
| GET    | /adventures?<params>            | Adventures Search | Visitor       |
| POST   | /adventures                     | Add Adventure     | Visitor       |
| GET    | /adventures/:advID:/            | Get Adventure     | Visitor       |
| PUT    | /adventures/:advID:/            | Edit Adventure    | Visitor       |
| DELETE | /adventures/:advID:/            | Delete Adventure  | Visitor       |

Possible adventure search parameters:

- **query**: Free form search
- **page**: Pagination (default 1)
- **title**: Search for titles containing *value*
- **publisher**: Limit to specific publisher (hardcoded list?)
- **edition**: Limit search to a specific D&D Edition
- **setting**: Limit search to a specific setting (hardcoded list?)
- **pub_xxx**: Limit to adventures published in the specific year (and maybe month and/or date)
- **level**: Limit to adventures where *level* is within the minlvl / maxlvl for the adventure.