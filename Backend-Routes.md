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
- `GET /api/groups/:group_id/event` 
returns show page of event
- `POST /api/groups/:group_id/event` 
creates an event
- `PATCH /api/groups/:group_id/event`
edit an event
- `DELETE /api/groups/:group_id/event` 
remove an event

## comments 
- `POST /event/:event_id/comments` 
creates a comment
- `DELETE /event/:event_id/comments/:id`
deletes a comment 
 
## join_groups 
- `POST /api/groups/:group_id/join_groups` 
joins a group 
- `DELETE /api/groups/:group_id/join_groups`
leaves a group

## rsvps 
- `POST /event/:event_id/rsvps` 
rsvps an event
- `DELETE /event/:event_id/rsvps`
cancels an rsvp 