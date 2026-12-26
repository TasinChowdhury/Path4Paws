# Path4Paws

A street animal rescue and adoption website.

## Overview

Injured or endangered street cats and dogs often get no help because people do not know whom to contact. Path4Paws connects the people who find these animals, the volunteers who rescue them, the shelter that manages the process and the people who adopt them.

**Project type:** Social Impact and Civic Technology

## User Roles

| Role | What they can do |
|---|---|
| Guest | Post an emergency report with a phone number and a description |
| User | Post emergency reports, view animals and send adoption requests |
| Volunteer | Accept, reject or request cases and mark animals as rescued |
| Admin (Shelter) | Check reports, approve volunteers, assign cases and manage adoptions |

## Main Features

- **Emergency report:** Anyone can post a photo, location and description of an animal in need, without logging in. Guests must give a phone number to discourage prank posts.
- **Volunteer assignment:** The admin offers a case to 4–5 available volunteers in that area. The first to accept gets the case.
- **Assignment request:** Volunteers can request a case from the reports page.
- **Rescue update:** The assigned volunteer marks the case as Rescued.
- **Adoption:** Logged-in users view animal details, write about themselves, give a phone number and send a request.
- **Admin panel:** Reports, volunteers and adoptions are managed in one place.


## Tech Stack

| Part | Technology |
|---|---|
| Backend | Laravel |
| Frontend | React |
| Rendering method | Client-Side Rendering (CSR) |
| Database | MySQL |
| Version control | Git and GitHub |

## Authentication

- JWT based authentication
- Role-based access for user, volunteer and admin
- Volunteers must give an NID or birth certificate number at signup and need admin approval
- ID numbers are stored encrypted and visible only to the admin

## CRUD Operations

| Data | Create | Read | Update | Delete |
|---|---|---|---|---|
| Reports | Guest, User | Admin, Volunteer | Admin, Volunteer | Admin |
| Animals | Admin | User, Admin | Admin | Admin |
| Adoption requests | User | User (own), Admin | Admin | User (own) |

## API Endpoints (Approximate)

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/register` | Create an account |
| POST | `/api/login` | Log in |
| POST | `/api/reports` | Create an emergency report |
| GET | `/api/reports` | View reports |
| PATCH | `/api/reports/{id}` | Update report status |
| DELETE | `/api/reports/{id}` | Remove a report |
| POST | `/api/reports/{id}/offers` | Offer a case to volunteers |
| POST | `/api/reports/{id}/requests` | Request a case |
| PATCH | `/api/assignments/{id}` | Accept, reject or approve |
| GET | `/api/animals` | List animals for adoption |
| GET | `/api/animals/{id}` | View animal details |
| POST | `/api/animals` | Add an animal |
| PATCH | `/api/animals/{id}` | Edit an animal |
| DELETE | `/api/animals/{id}` | Remove an animal |
| POST | `/api/adoptions` | Send an adoption request |
| GET | `/api/adoptions` | View adoption requests |
| PATCH | `/api/adoptions/{id}` | Approve or reject a request |
| DELETE | `/api/adoptions/{id}` | Cancel a request |
| PATCH | `/api/volunteers/{id}` | Approve a volunteer or change availability |

## UI Design

Mock UI: https://canva.link/2s9lkkyfznii4o4

## Milestones

### Milestone 1: Accounts and reports
- Database setup
- Signup, login and roles
- Emergency report for guests and users

### Milestone 2: Rescue
- Volunteer approval
- Case offers and assignment requests
- Volunteer dashboard and rescue status

### Milestone 3: Adoption and release
- Animal listing and details
- Adoption requests and approval
- Admin panel
- Testing and deployment

## Team

| Member | Role | Responsibility |
|---|---|---|
| Tasin Chowdhury | Lead | Manages issues, milestones and meetings, helps both sides |
| Tahsin jannat Ohi | Front-end Developer | Builds the React interface and connects the API |
| sumaia Farhin Maliha | Back-end Developer | Builds the Laravel API, database and deployment |
