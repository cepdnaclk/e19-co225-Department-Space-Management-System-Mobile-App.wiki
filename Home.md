<h2 align="center">Department Space Management System Mobile App</h2>
<p align="center"><img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/spacemaster.png" width="700" height="100">
</p>
<p align="justify"><b>SpaceMaster is a comprehensive app designed to simplify the management and utilization of available spaces within an organization. With real-time information and user-friendly features, SpaceMaster empowers users to efficiently reserve and access various spaces, such as conference rooms, meeting areas, workstations, and shared facilities. With its intuitive interface and powerful features, SpaceMaster streamlines space management, enhances collaboration, and optimizes resource allocation within organizations, ultimately improving productivity and efficiency.</b></p>
<p>Note: This app supports the android versions 7.0 afterwards.</p>
<p> </p>
<p align="center">
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/logo.png" width="100" height="100">
</p>
<p align="center">
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/android.jpg" width="120" height="30">
</p>

## The App

https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/assets/115539854/ad65f137-8907-4a48-9399-9b8e054d5e6a

### Space Reservation and Availability

Users can easily check the availability of various spaces such as conference rooms, meeting areas, workstations, and shared facilities. The app provides real-time information on space availability and allows users to make reservations right from their mobile devices.
<p>Click new booking to make a reservation.</p>
<p >
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/book.png" width="250">
</p>

### Waiting List Management

The SpaceMaster app includes a waiting list feature for spaces that are already booked. Users can add themselves to the waiting list and receive notifications when a cancellation occurs. The app automatically notifies the next person on the list and allows them to confirm or cancel the reservation.
<p >
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/notify.jpg" width="250">
</p>

### Responsible Persons and Registration

To ensure smooth reservation processes, users can add responsible persons for each reservation. The app provides a dropdown list of registered users who can be selected as responsible persons. This feature helps in managing and coordinating reservations effectively.
<p>By clicking Responsible Persons the responsible persons, a list with check boxes may appear. You can choose one person or more from it.</p>
<p >
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/menu.jpg" width="250">
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/resperson.jpg" width="250">
</p>

### Reservation Editing and Validation

Users have the flexibility to edit their reservations. However, when users attempt to change the place, date, or time of a reservation, the app validates the new values and checks space availability. This validation process prevents conflicting reservations and ensures accurate scheduling.
Admins can view the reservations and they can remove reservations, if the user checked a checkbox of a responsible person(Admin) from the list before booking.
<p >
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/resperson.jpg" width="250">
</p>

### Reservation Management and Duration

The SpaceMaster app offers comprehensive reservation management features. Users can cancel their own reservations, and responsible persons listed in a reservation also have the authority to cancel it. Additionally, users can view reservations for a particular space within a selected duration, ranging from past to future dates. The maximum duration for viewing reservations is set to 30 days.
<p>The following image shows the available dates in yellow color and availabe time of a paticular space.</p>
<p >
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/availble.jpg" width="250">
</p>
<p>The following image shows the available spaces at a paticular date and time range.</p>
<p >
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/bytime.jpg" width="250">
</p>

## Control Flow
<p>
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/controlflow.png">
</p>

## Database Connection
<p align="justify">
In SpaceMaster, the database connection is a crucial component that enables the app to store, retrieve, and manage data related to available spaces, reservations, user information, and other relevant entities. Firebase Realtime Database is used as the database solution for SpaceMaster, providing real-time synchronization and seamless data access across multiple devices.</p>
<p>
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/databaseconection.png" width="865" height=400>
</p>

## Building Blocks
<p align="justify">
SpaceMaster leverages the power of Firebase, a comprehensive backend platform, to enhance its functionality and provide a seamless user experience. Firebase offers a range of services that are utilized in various aspects of the app.
Firebase Authentication is integrated into SpaceMaster to handle user registration and login. Users can securely create accounts, sign in, and manage their credentials. This ensures that only authorized users can access and interact with the app's features.
The app's real-time information, such as available spaces, reservations, and user data, is stored and synchronized using Firebase Realtime Database. This allows users to view up-to-date availability and make reservations in real-time. Any changes made by users or updates from the system are instantly reflected across all connected devices.
Firebase Cloud Storage is utilized to securely store images related to available spaces, user profile pictures, and other file attachments. This ensures that the app can efficiently manage and retrieve media assets as needed.</p>
<p>
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/buildingblocks.png" width="865" height=400>
</p>
<p>
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/androidstudio.jpg" width="100" height=100> 
<img src="https://github.com/EshanJayasundara/e19-co225-Department-Space-Management-System-Mobile-App/blob/main/docs/images/firebase.png" width="100" height=100>
</p>


## Conclusion

The SpaceMaster app simplifies the process of reserving and managing spaces. With its user-friendly interface, real-time availability updates, waiting list management, and robust reservation features, it's an indispensable tool for efficient space utilization in any organization.

