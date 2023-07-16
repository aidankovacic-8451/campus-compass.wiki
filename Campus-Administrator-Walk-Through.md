# CampusCompass Campus Administrator Basics
## Accessing the Web Portal
First, access www.campuscompass.com (NOT A REAL URL). Click on "Campus Administrator Login". Input the credentials given to you by the CampusCompass team. 
You will then be prompted to change your password from the one given by our team to one of your choosing.

![Screenshot 2023-07-16 at 2 55 05 PM](https://github.com/aid-kov/campus-compass/assets/95648995/399dd145-7396-4ed1-8b10-e57bcb7c96ad)

![Screenshot 2023-07-16 at 3 24 27 PM](https://github.com/aid-kov/campus-compass/assets/95648995/69a43a52-4e7a-47d8-adbc-dd6686585f82)

Once you have reached this point, there are a few things you can choose to do, explained below:

# Uploading a building schematic
## Uploading a file

![Screenshot 2023-07-16 at 2 56 47 PM](https://github.com/aid-kov/campus-compass/assets/95648995/eafc3944-2e55-47d8-8855-a8e5a94a2e93)

To upload a building, simply drag and drop a picture of your building schematic into the campus compass window. Alternatively, you can click on "Upload Schematic" and select the image of your schematic using your file manager. You can also choose to upload multiple schematics, one for each floor.

## Creating a building

![Screenshot 2023-07-16 at 3 05 11 PM](https://github.com/aid-kov/campus-compass/assets/95648995/0812d472-a394-4076-bdd9-686d72e5ae17)

From here, you can choose which schematic image corresponds to each floor of the building.
For each floor, you can view the uploaded schematic and proceed to label features of that floor.
There are many types of features, each of which have their own properties, described below:

- Classroom
  - Name
  - Room number
  - Capacity
- Staircase
  - Bottom floor
  - Top floor
  - Excluded floors
- Elevator
  - Bottom floor
  - Top floor
  - Excluded floors
- Bathroom
  - Capacity
- Water Fountain
- Hallway Node (Special)
  - Connected features
  - Note: This is useful for when the auto-generated hallway nodes fail

These can be placed by clicking on their node type in the editor, clicking the desired location on the schematic, and filling in the required information for the node type.

Once you are done placing your nodes, click "save". CampusCompass will generate the hallway nodes required to connect each of the classrooms and display them to you asking for your approval. If it did not generate correctly, click "regenerate" or "edit manually". Otherwise, click "Approve". This will enter your building into the CampusCompass system, making the building available to users. 

## Editing a building
To edit a building, simply click on the "Edit a Building Schematic" button on the main dashboard and select the building you wish to edit. You will be entered into the same editor as if you were creating a building, but with your current nodes being shown.

## Unpublishing a building
Sometimes there can be a critical error in building labelling or generation, or a building may no longer be in operation. To un-publish a building, simply open "Edit a building schematic" and click "Unpublish" in the top right corner of the editor and click "I'm sure" in the dialog window that appears.

# Viewing Campus Statistics
## Statistics Viewing
On the main dashboard, click "View your stats". This will open a web panel that will show many different statistics about your building schematics/campus.
- Most Searched Buildings
  - Shows how many routes have been generated for each campus building.
- Weekly Users
  - Shows how many unique users have searched for a route on your campus on any given day of the week.
- Active Users
  - Shows how many users are currently viewing a route generated for a building on your campus.
- Average Route Time
  - Shows the average time for each students' routes
- Returning Users
  - Shows the number of users who have searched for a route on your campus more than once.