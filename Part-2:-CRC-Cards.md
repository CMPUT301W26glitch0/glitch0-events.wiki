Page displaying the CRC Cards for Project Part 2.

# Profile
## profile
| Responsibilities | Collaborators |
| :--- | :---: |
| stores name, email, phone number, geolocation and can identify user by device | event |
| can be edited| Organizer |
| can be deleted| Entrant |
| Admin can remove if it is inappropriate | admin |
# Lottery
## lotteryPool
| Responsibilities | Collaborators |
| :--- | :---: |
| opens for events and is open until deadline | event |
| randomly selects entrants from pool after deadline | Organizer |
| provides the result of selection for each entrant | entrant, notification, lotteryDB |
| when entrant declines invitation or does not accept it, it draws again to fill the spot | entrant, notification, lotteryDB |
## lotteryDB
| Responsibilities | Collaborators |
| :--- | :---: |
| stores all entrants and their selection result | lottery |
| can delete applicants when they withdraw application | entrant |
| can update applicant status upon draw or other changes in status | lotteryPool, entrant |
# Notification
## notification
| Responsibilities | Collaborators |
| :--- | :---: |
| notification sent to entrants | entrant |
| contains information about the event | event |
| can be sent by organizers | organizer |
## notificationDB
| Responsibilities | Collaborators |
| :--- | :---: |
| stores logs of notification and related information | notification |
| can update information such as change in entrants | entrant, entrantDB, organizer |
# Poster
## poster
| Responsibilities | Collaborators |
| :--- | :---: |
| contains image file of poster | posterDB | 
| poster is created for an event | event |
| organizers upload and edit the poster | organizer |
## posterDB
| Responsibilities | Collaborators |
| :--- | :---: |
| can upload, create or delete poster | poster |
| admin can remove inappropriate poster | admin |
# Entrant
## entrant
| Responsibilities | Collaborators |
| :--- | :---: |
| can view list of events and filter them | event |
| can view, edit or delete profile | profile |
| can freely join and withdraw events and view logs of history of registration | organizer |
| can receive notification or turn it off | notification |
| can be drawn from lotterypool and redrawn if some entrants leave the pool | lotteryPool |
| can accept or decline invitation | notification, lotteryPool |
| can view number of applicants to the event | event, lotteryPool |
| can be informed about criteria or guideline of the event | event, eventDB |
| can signup for event in event detail page or QR code | event, eventDB |
## entrantDB
| Responsibilities | Collaborators |
| :--- | :---: |
| can create, edit and delete profile | entrant |
| admin can remove profile | admin |
| can read event, event detail and related content such as poster | event, eventDB, lotteryDB, poster |
| can read history of application and their result | entrant |
# Admin
## admin
| Responsibilities | Collaborators |
| :--- | :---: |
| able to browse and remove event and poster | event, poster |
| able to remove profile | profile |
| able to remove organizers | organizer |
| able to browse notification history | notification |
## adminDB
| Responsibilities | Collaborators |
| :--- | :---: |
| stores login information for admin | admin, posterDB, eventDB, profileDB, notificationDB |
# Organizers
## organizer
| Responsibilities | Collaborators |
| :--- | :---: |
| can open pools and registration period for event| lotteryPool |
| can upload poster for event | poster |
| can upload details of event | event |
| can view list of entrants | entrant |
| can send notification | notification |
| can enable or disable geolocation requirement | event, lotteryPool |
| can set limit for waiting list and attendee | event, lotteryPool |
| can choose to draw for replacement entrant when entrants leave | event, lotteryPool |
## organizerDB
| Responsibilities | Collaborators |
| :--- | :---: |
| stores organizer's information | organizer, posterDB, eventDB, notificationDB | 
# Event
## event 
| Responsibilities | Collaborators |
| :--- | :---: |
| contains event details such as organizer, name, date, price, number of spot, poster, waiting list, location and QR code | organizer |
| has waiting list for entrants | entrant |
| draws from entrant pool after registration period | lotteryPool |
## eventDB
| Responsibilities | Collaborators |
| :--- | :---: |
| stores, updates and deletes event details such as organizer, name, date, price, number of spot, poster, waiting list, location and QR code | event |

