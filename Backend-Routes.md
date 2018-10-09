# HTML
- `GET / StaticPagesController#root`

# API Endpoints
## users 
- `GET /api/users`
returns the user information of groups associated with as well as comments and calendar 
- `POST /api/users`
sign up

## session
- `POST /api/session`
login
- `DELETE /api/session`
logout 

## groups
- `GET /api/groups`
returns relevant groups based on filter
- `GET /api/groups/:id` 
returns show page of group with events
- `POST /api/groups` 
creates a group
- `PATCH /api/groups/:id`
edit a group
- `DELETE /api/groups/:id` 
remove a group

## events 
- `GET /api/groups/:group_id/events` 
returns index page of event
- `GET /api/events/:event_id`
return show page of event
- `POST /api/events` 
creates an event
- `PATCH /api/events`
edit an event
- `DELETE /api/events/:id` 
remove an event

## comments 
- `POST /comments` 
creates a comment
- `DELETE /comments/:id`
deletes a comment 
 
## join_groups 
- `POST /api/join_groups` 
joins a group 
- `DELETE /api/join_groups/:id`
leaves a group

## rsvps 
- `POST /api/rsvps` 
rsvps an event
- `DELETE /api/rsvps/:id`
cancels an rsvp 