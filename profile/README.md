## Overview

Urban trees provide shade, regulate temperature, improve air quality and contribute to the wellbeing
of the people who live around them. Managing this heritage starts with knowing which trees exist,
where they are and what condition they are in. In Portugal, it is also a legal obligation:
municipalities must build and maintain a complete, georeferenced inventory of their urban trees,
review it periodically and publish it as open data.

In practice, this inventory is still built largely on foot. Survey teams walk the streets, identify
and measure each tree, and record the data on paper or in spreadsheets. It is slow, costly and
quickly outdated. The obvious technological answer, detecting trees automatically with computer
vision, runs into a less visible obstacle: detection models need large amounts of correctly
labelled, georeferenced images, and suitable datasets for this purpose do not exist.

TreeLens addresses both problems at once. Instead of relying only on technical teams, it invites
the population to take part in cataloguing the city's trees. Citizens photograph and register trees
through a mobile app, field teams run organised survey campaigns, and municipal technicians validate
every contribution before it enters the official inventory. The validated contributions become the
labelled dataset that automatic detection needs, and the corrections made along the way are used to
improve the models over time.

TreeLens is a support tool, not a decision-maker. No tree enters the official inventory without
approval from a municipal technician, and the platform never decides interventions such as felling
or pruning.

Developed by Francisco Baptista, Inês Batista, Marcos Costa, Maria Quinteiro and Luís Correia, under the guidance of our advisors Prof. João Almeirda, Vicente Barros and Sebastião Teixeira.

## How it works

1. A contribution is made. A citizen or a field surveyor photographs a tree. The location comes
   from the device, or the user marks the tree's position on a map.
2. Privacy is protected. Faces and licence plates captured by accident are blurred before an
   image is stored, and only the position of the tree is recorded, never that of the user.
3. A technician reviews it. The contribution joins a review queue, where it is approved or
   rejected with a recorded reason, and corrected when necessary.
4. The inventory grows. Approved trees become part of the official, georeferenced inventory,
   with a full history of who changed what.
5. The data feeds the models. Every approved contribution is a verified example that links an
   image to a confirmed species and location. In a later stage, automatic suggestions join the review
   queue, and the technicians' decisions are used to retrain the models.

## Who uses TreeLens

| Role | What they do |
| :--- | :--- |
| Tree Enthusiast | A citizen who photographs and catalogues trees, follows the status of their submissions, explores the inventory on a map and takes part in the game. |
| Field Surveyor | A member of a municipal field team who carries out the survey tasks assigned to them within a defined zone. |
| Municipal Technician | Reviews and validates what enters the inventory, corrects attributes and resolves duplicate records. |
| Municipal Administrator | Defines survey zones and tasks, manages accounts and roles, follows statistics by street or parish, compares surveys and exports the inventory. |

## Main features

### Community contribution
- Photograph a tree and receive a provisional identification of its species, or only its genus when
  the species cannot be determined. The result stays provisional until a technician validates it.
- Mark a tree's position manually on the map when a photo has no location data.
- See the existing record when the tree is already in the inventory, instead of creating a duplicate.
- Follow the status of every submission (pending, approved or rejected), with the reason for any rejection.
- Explore the inventory on a map and open the record of any tree.

### Gamification
A layer inspired by Pokémon GO, Duolingo and TikTok, built around a clear purpose: collecting
more and better data where it is needed.
- Points, pending until a technician approves the submission and discarded if it is rejected.
- Bonus for the first person to register a tree that is not yet in the inventory.
- Priority zones that multiply the points of photos taken inside them, steering effort toward
  under-mapped areas.
- Daily streaks and reminders, leagues and leaderboards, friends, a personal collection
  of species and a mascot that reacts to the user's progress.

### Field survey work
- Each surveyor sees only the tasks assigned to them, with the zone, deadline and status.
- Submissions are accepted only inside the task's zone.
- Surveyors can confirm, correct or flag each detected tree, add observations and mark the task as complete.

### Validation and quality control
- A queue of pending items from citizens, surveyors and, later, automatic suggestions.
- Approve, reject with a reason, or correct species, location, size or condition.
- Duplicate detection, plus manual merge and split of records.
- A complete history for every tree.

### Administration and oversight
- Create and edit survey zones, assign them to surveyors and monitor progress.
- Manage accounts and roles with strict, role-based access.
- Statistics by street or parish, comparison between two surveys of the same zone, and export of the
  inventory in open, standard formats without personal data.

### Automatic detection and the learning loop 
A background service that locates a tree in an image, estimates its position, crops the region of
interest and predicts its species. Its suggestions reach technicians only as suggestions, and every
approval, rejection or correction is stored as a labelled example to retrain the model.

### Privacy by design

- Faces and licence plates are blurred before an image is stored. Until the automatic mechanism is
  in place, a human reviewer confirms that none are visible.
- The app reads the location only at the moment of submission, never in the background.
- Users choose between a **public and a private profile** at registration. A private profile keeps
  submissions out of the public dataset and off the community map.
- Users can see, correct, export and delete their data. When an account is deleted, the photos are
  unlinked from the person and remain as anonymous, blurred images.
- Every image can be reported, which hides it until a technician reviews it.


## Architecture

TreeLens is organised as a set of containerised services, each with a single responsibility, placed
behind one secure entry point. Every request, whether it comes from the web interface or from the
mobile application, first reaches the reverse proxy, which forwards it to the right service and is the
only component exposed to the outside. Alongside it, an authentication service handles identity and
role-based access, so that each of the four user roles can reach only the features that belong to it.

Authenticated requests are handled by the Core API, which holds the business logic of the platform
and coordinates its three data stores. The relational database, with geospatial support, keeps the
inventory and the content shown in the interfaces, such as users, tasks, submissions and the position
of each tree. A file-based storage keeps the catalogued photographs, and an in-memory storage keeps
the data that changes constantly in the game, such as points, daily streaks and leaderboards, so that
it can be shown to users without delay and without adding load to the main database.

Photographs that need to be analysed are handled by a dedicated cataloguing path. A catalog service
receives each cataloguing request and passes it, through a message queue, to an image processing
service, which locates the tree in the image, estimates its position and suggests a species. The queue
allows this analysis to run in the background without making users wait. The results are saved in the
same inventory, where they remain subject to review by a municipal technician, who always has the
final decision.


## Documentation

The full documentation, including the milestones, requirements, use cases, user stories, meeting
notes and architecture, is available on the
[documentation website](https://treelens.github.io/documentation-website/).
