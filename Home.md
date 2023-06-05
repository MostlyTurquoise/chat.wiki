# Welcome to the wiki for the Blub API!

## Endpoints

### `GET` endpoints:

- `/user/:id`  (Auth required) ~_wip_~
  - Returns public user data of the user with the provided `id`
  - Returns all own user data (inc. settings) for own user if no `id` is specified
- `/system/:id` (Auth Required)
  - Returns public system data of the system with the provided `id`
  - Returns all own system data (inc. settings) for own system if no `id` is specified
- `/message/:channel/:id` (Auth required)
  - Returns the message info of the message matching `id`
  - Currently useless, will implement anyway
- `/channel/:id?range` (Auth Required) ~_wip_~
  - Returns the contents of channel `id` (last 50 messages / messages of ids in `range`)
  - Returns the settings of channel `id` if user permissions allow
- `/update` (Auth Required)
  - Subscribes to Server Side Event updates
- `/build` (No Auth) ~_to review_~
  - Returns backend build (status of service, etc, see `server-config.json`)
- `/perpetuator` (No Auth) ~_to review_~
  - Returns BS value
  - Sets timer to call corresponding perpetuater enpoint
- `/ping` (No Auth) ~_to review_~
  - … pretty self explanatory

### `POST` endpoints:

- `/send/:channel` (Auth Required)
  - Fields: content ~ message string
  - Headers: Session implies User
  - Adds message meeting requirements to the specified chat (assuming user perms succeed)
  - Returns action status
- `/signup` (No Auth)
  - Fields: username, password, signup token, email (maybe in future?)
  - Adds a user with the provided username, password, and email, and permissions given by signup token. Then uses Login’s action on this new user.
  - Returns session ID / additional data needed / action status
- `/login` (No Auth)
  - Fields: username/email, password
  - Creates a new session for the user whose credentials match
  - Returns session ID

### `PATCH` endpoints:

- `/message/:channel/:id` (Auth Required)
  - Fields: message update ~ update contents
  - Headers: Session implies User
  - Updates message according to contents, e.g. hiding, editing.
  - Returns action status
- `/user/:id` (Auth Required)
  - Fields: …settings ~ …setting values
  - Headers: Session implies User
  - Updates user `id` (or own user if no `id` specified) settings fields to provided values, providing that the session allows for this. Some value updates may require additional confirmation.
  - Returns action status / additional data needed
- `/system/:id` (Auth Required)
  - Fields: …settings ~ …setting values
  - Headers: Session implies System
  - Updates system `id` (or own system if no `id` specified) settings fields to provided values /adds system setting field update request for the provided update, providing that the session allows for this. Some value updates may require additional confirmation.
  - Returns action status / additional data needed
- `/channel/:id` (Auth Required)
  - Fields: …settings ~ …setting values
  - Headers: Session implies User
  - Updates channel `id` settings fields to provided valies / adds channel setting field update request for the provided update, providing that the session allows for this. Some value updates may require additional confirmation.
  - Returns action status / additional data required