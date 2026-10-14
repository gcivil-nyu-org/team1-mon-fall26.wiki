## Request & Manage Bookings

### Sequence Diagram

<img width="800" src="https://github.com/user-attachments/assets/bdf510e5-4b42-4be8-a4f5-9536963797c3">


### Deployment Diagram
> **Note:** This deployment diagram uses a hypothetical tech stack. Final technology choices may change as development of the PawPal platform progresses.
<img width="800" src="https://github.com/user-attachments/assets/ac7eab79-00c4-404f-ba4b-0441aa733080">

### Activity Diagram
<img width="800" src="https://github.com/user-attachments/assets/7969b7e0-2aa5-4c27-9dc4-62f8d1b076f4">

### Use of UML

**Our decision:** We chose to use UML for the High Level Design of the **Request & Manage Bookings** epic, but only the diagram types that helped us design and build this epic.

### Why We Chose to Use UML
- **It is central and involves several parts of the system.** A booking connects the pet owner, the caregiver, pet profiles, and caregiver availability. Text alone made it hard to see who does what and in what order.
- **Shared, standard language.** UML is widely understood, so every team member and any reader of this wiki can follow the design without extra explanation.
- **Agreement before coding.** The diagrams helped us agree on the booking flow, the booking statuses, and the responsibility for each step before implementation.
- **Finding gaps early.** Drawing the diagrams exposed gaps in our user stories, such as a missing *Completed* booking status and the need to free a caregiver's time slot when a booking is canceled. Fixing these during design is cheaper than fixing them in code.

### UML Diagrams We Used
| Diagram | Why we used it |
|---|---|
| **Activity diagram** | Shows the full booking flow and its decision points (request valid?, accept request?, plans changed?, cancel allowed?). Swimlanes show what the Pet Owner, the PawPal system, and the Caregiver each do, and which steps set the booking status to Pending, Accepted, Declined, or Canceled. |
| **Sequence diagram** | Shows the messages between the booking page, booking service, and database when a booking is submitted, viewed, or canceled. This guides how we build our pages, server logic, and database operations. |
| **Deployment diagram** | Shows where each part of PawPal runs and how the parts connect, including the external data source for pet-friendly locations. |

### Where We Chose Not to Use UML
| Diagram | Why we did not use it |
|---|---|
| **Class diagram** | Our data model is still changing as we refine user stories. We will add one once our models are stable. |
| **State machine diagram** | A booking has only five statuses (Pending, Accepted, Declined, Canceled, Completed). Our activity diagram shows how a booking becomes Pending, Accepted, Declined, or Canceled, and our user stories define that an Accepted booking becomes Completed after its scheduled date. This was simple enough not to need a separate diagram. |
| **Use case diagram** | Our High Level Context Diagram on the *High Level Analysis* page already shows each user role and the epics they use. |

Using only the diagrams that added real value kept our design clear and useful without slowing the team down.