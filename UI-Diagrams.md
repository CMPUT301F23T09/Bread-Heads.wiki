These are the original UI mockups of the different screens on our app. Our final product mostly stuck to these with minimal modification. See [storyboard](https://github.com/CMPUT301F23T09/Bread-Heads/wiki/Storyboard) to view the updated version of these screens in context with labels of what user stories they addressed.

# Item List (Main Menu) 
![main menu item list](https://github.com/CMPUT301F23T09/Bread-Heads/assets/70915141/60e29ade-b162-47bd-9e56-c810eacd8574)

- **Main Menu Item List**: Displays all items stored in the database. The main port of access for the different items. From this screen, users can add see a brief summary of existing items (showing description, make, model, date, value), add and delete items, search, sort, or filter the list, or change their current username. Rows can also be tapped to show more detail.
  - (a) Change user button
  - (b) Displays current username
  - (c) Delete item button
  - (d) Filter list button; when filter is active, converts into a disable filter button
  - (e) Search list for keyword button
  - (f) Add item button
  - (g) Individual row in the list; each row represents one item, and tapping a row expands it (see "Expanded Item View")
  - (h) Bottom bar; if tapped, sort functionality appears (see "Sorting View")
  - (i) Total value of all rows currently displayed
- **Expanded Item View**: Expands the item, showing all its details. Notably, expanding a list shows its tags and its photos. Users can edit the item or condense the list. Tag list is horizontally scrollable if it gets too long, while the displayed image (if it exists) has dedicated navigation buttons.
  - (j) Edit entry button; Condense item view button
  - (k) Previous photo (if multiple exist)
  - (l) Next photo
- **Sorting View**: Shows main menu with sort functionality enabled.
  - (m) Sort order (ascending or descending; descending by default)
  - (n) Sort parameter (Date by default); tapping this opens a dropdown box that lists the different possible sort parameters, as pictured

# Item and User Selection
![item selection and user](https://github.com/CMPUT301F23T09/Bread-Heads/assets/70915141/86bdb7b0-0c07-4cee-b728-eb6b5655fd3e)

- **Item Selection**: Checkboxes appear next to items to allow for applying actions to multiple entries (either bulk deletion or bulk tagging).
  - (a) Checkboxes replace edit buttons to indicate whether an item is selected or not
  - (b) Confirm button
  - (c) Cancel button
  - (d) User prompt; instructs user on what happens to selected items (adds tags to items or deletes them)
- **Bulk Tag Adding**: After choosing items with the Item Selection UI, allows users to specify which tags they are adding. 
  - (e) Checked tags will be added to all previously selected elements
- **Change User Screen**: Screen for changing a user's name. If the user enters a novel name, an entry in the database is created for them; otherwise, they are associated with the existing entry of that name.
  - (f) Username entry box
  - (g) Confirm button
  - (h) Cancel button

# Add or Create Item
![add or create item popup](https://github.com/CMPUT301F23T09/Bread-Heads/assets/70915141/727675d4-0add-4c39-83d1-b8e4c7b236f4)

- **Add or Create Item Popup**: Allows for specifying the values of a new item, or changing the values of an existing item. Contains fields for the different parameters of the item. Vertically scrollable, showing image info near the bottom.
  - (a) Add or remove tags
  - (b) Camera button; when pressed, opens dropdown allowing for selection of whether to take a new photo, use an existing photo, or scan a barcode and fill in item details from that
  - (c) Cancel button
  - (d) Confirm button
  - (e) Previous photo
  - (f) Next photo
  - (g) Delete image popup button; appears on long-pressing image, disappears when changing image or view

# Photos and Barcodes
![photos](https://github.com/CMPUT301F23T09/Bread-Heads/assets/70915141/710c4f68-8911-4c82-ab83-f06b0e842217)

- **Barcode Scanner**: Screen for scanning barcodes, allowing users to populate item info based on barcode information.
  - (a) Camera view, with the detected barcode highlighted
  - (b) Scan button
- **Take Photo**: Screen for taking a new photo to attach to an image.
  - (c) Camera view
  - (d) Capture photo button
- **Select Photos From Gallery**: Screen for attaching an existing image from the phone's photo gallery or internal storage.
  - (e) Previews of images from gallery
  - (f) Check indicates selected images; multiple can be attached at once

# Keyword Search and Tags
![tags and search](https://github.com/CMPUT301F23T09/Bread-Heads/assets/70915141/52e20f7d-dc5b-4312-ae73-1d45606cc374)

- **Search/Filter by Keyword**: Popup for searching or filtering the list by a specific keyword.
  - (a) Keyword entry field
  - (b) Cancel button
  - (c) Confirm button
- **Add Tags to Item**: Popup for adding existing tags to an item. Multiple tags can be added at once by checking them. Tapping outside the pop-up hides it, applying the selected tags to the item.
- **Create New Tag**: Popup for creating a new tag that can be applied to items.
  - (d) Tag name entry field
  - (e) Confirm button
  - (f) Cancel button