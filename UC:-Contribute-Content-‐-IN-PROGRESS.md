**Description:** <!-- Brief description of the use case. Should include initiating actor and a brief description of the outcome(s) of this use case -->

This use case enables Content Contributor to contribute one or more images to the Media Commons, offering evidence of their license to the content, specifying how it may be used by others, and selecting the Commons Classification Dimension(s) they feel are appropriate to the specific contribution(s).  At the conclusion of this use case, the contributor's content will be in the commons media library, marked with evidence of authorship and terms of use, and tagged with the Creator's Classification Dimensions.  

This Use Case is rather complex, with many alternate flows.  To help me author this draft, I've split up the larger UC of Contribute Content into four four parts, as shown in [Graphic Breakdown of Contribute Content Use Case for Media Commons].  An update to this use case could further distinguish these parts by providing a Main Flow, Alternate Flows, and Postconditions for each part.  Or, if needed, each of these four parts could become standalone use cases.  For the present all four parts are blended within the Main and Alternate Flows, beginning below this graphic.


**Actor:** <!-- List of actors involved in the use case. Must include _**initiating actor**_ -->
* Content Contributor

**Preconditions:** <!-- What is assumed to be true prior to the start of this use case -->

* Actor is a member of the Commons with a role that grants them permission to contribute content, and a place to store their content (e.g. a dedicated folder) (see UC: Add Individual to Commons).

**Post-conditions:**
The four parts can stand on their own (See Issues)
* At the end of Add Content - The added Content can be seen as inside the commons, but flagged as Needs License, and Needs Terms of Use (or something equivalent).  There is no requirement for the Actor to do their own classification of their content.
* At the end of Provide License (Right) to Contribute Specific Content to Media Commons - The flag that the content Needs License is removed.
* At the end of Specify Terms of (Re)-Use - The flag that the content Needs Terms of Use is removed.
* At the end of Assign Dimensions (Categories) - The Creator's Classification Dimensions of the added content can be reviewed in the Media Commons.


**Assumptions:**
The system has a selection list of Widely-Used Copy Right Agreements


## Main Flow

### Add Content

1. This use case starts when a Content Contributor invokes the Add Content function.
1. The system presents the Contribute Content Page that offers them the choice to either upload a file or to specify it's URL.
1. <!-- the Contribute Content page will be hyperlinked to the wireframe included at the bottom of this use case. --> 
1. The actor chooses the Provide URL Option
1. The system displays a browser.
1. The actor navigates the browser, locates the desired URL, and cut-and-pastes the URL into the Content field, and selects an Enter function.
1. The system acknowledges successful acceptance of the added content.

Note: There is no requirement that the actor specify the license, or the terms of use, at the time the content is placed into the Media Commons.  (See Issues)


### Provide License (Right) to Contribute Specific Content to Media Commons

This is a continuation of the main flow after Add Content (See Issues)

1. The system displays "License Needed" for the Added Content with a choice for the actor to either: 1) Upload the License, 2) Provide URL to the License (authorization), 3) indicate Original Work (of the actor), or 4) "I'll Provide it Later".  
1. The actor selects the Original Work Option.
1. The system acknowledges that it will classify the License to Use(Contribute) as "Original Work" of the Content Contributor.


### Specify Terms of (Re)-Use

This is a continuation of the main flow after Add Content, and may occur before or after Provide License.  (See Issues)

1. The system displays "Terms of Use Needed" for the Added Content and a choice for the actor to either: 1) Upload a File with the terms, 2) Provide a URL containing the terms, 3) select from a drop down list of Widely-Used Copy Right Agreements, 4) Compose Custom Terms of Use (enter text), or 5) "I'll provide it Later".
1. The actor chooses to use the drop down list and the system displays a scrollable table of Widely-Used Copy Right Agreements.  Each entry in the table has a Name, Short Description, and the ability for the actor to access the complete description.
The actor reviews the list and selects one (and only one) Widely-Used Copy Right Agreement.
The system associates the selected agreement with this specific content and displays the selected agreement Name and Short Description.


### Assign Dimensions (Categories)

This is a continuation of the main flow after Add Content, and may occur before, after, or in between Provide License, Specify Terms of Use.  (See Issues)

1.  While displaying the Added Content, the system provides the Actor with options to 1) Create a Category/Dimension, and 2) Review a Media Commons Selection List of Categories/Dimensions.  For each item in the selection list, the system displays the Name and/or Short Description, and a means for the actor to request an Expanded Description.
1.  The actor scrolls through the Media Common's Selection list, and decides upon the dimensions to associate with the Added Content. Zero or more selections are valid.  The actor opens and closes Expanded Descriptions as needed to make decisions.  The actor must be able to check and uncheck items in the selection list.  The system provides a Clear All Selections function.
1.  The system "makes active" an Assign button when one or more items in the list are selected.  If the actor de-selects all selected items (individually or through the Clear function) then the system makes the Assign Selections function in-active.
1.  When ready to commit the selected items, the actor does so by invoking an Assign Selections function.
1.  The system displays a scrollable list of the categories/dimensions of the Contributors Assigned Categories (if forget what I've been calling this)

### End of Main Flow

1. This use case ends after all four parts have been completed and the added content can be successfully reviewed, to include the License Authorization(s), Terms of Use, and Creator's Classification.


## Alternate Flows

### Add Content

1. Upload a File of Content option
1. The system presents a browser of the Actor's File System.
1. The actor navigates their file system to locate the file(s) to upload.
1. The actor indicates the file (or files?) to upload to the system.
End of Upload a File of Content option

### Provide License (Right) to Contribute Specific Content to Media Commons

The actor provides evidence of their authorization to use (add) this specific content.
Upload the License, Provide URL for the License Option, I'll Add it Later Option.
The system acknowledges receipt of the License to Use.


### Specify Terms of (Re)-Use, Assign Dimensions (Categories)

Provide a URL for the Terms of Use (file?) alternate flow
1.  The actor selects the Provide URL for the Terms of Use option.
1.  The system displays a means for web page navigation.
1.  The actor navigates the web to the desired URL, and cut-and-pastes the URL for the Terms of Use into the system.
End of Provide a URL for the Terms of Use alternate flow

Upload Terms of Use (file?) alternate flow
1. The actor selects the Upload Terms of Use option
1. The system presents a browser of the Actor's File System.
1. The actor navigates their file system to locate the file(s) to upload.
1. The actor selects the file to upload to the system.
End of Upload Terms of Use alternate flow

Actor selects the Custom Terms of Use Agreement Option.  
The system displays a long-text RTF-enabled field.  
The actor types text (or cut-and-pastes) to create a Custom Terms of Use and when ready Enters the text into the system.
The system associates the entry with this specific Content.

Actor creates a Custom Terms of Use by modifying a widely-used agreement:
1.  The actor Selects the Terms of Use associated with the content, selects to view the Long Description, and selects to edit/customize the Long Description.
1.  The system verifies the actor has edit permission and enables the contents of the Long Description to be edited/customized.  
2.  The actor has the option to Cancel the edit without modification.
1.  The system does not accept customizations of the Long Description until the actor selects SAVE/ENTER.  
1.  The system changes the values in the Name and Short Description fields (to grey font, or blank field), and prompts the actor to modify these fields of the now-modified-widely-used Terms of Use Agreement.
The actor customizes the Name and Short Description fields and selects SAVE/ENTER, as he/she/they wish, but customization is not a requirement.
The system displays an indication that the widely-Used agreement has been Customized, and provides the actor the ability to view the Widely-Used Agreement in it's unmodified form.  

******* the values of the Name and Short Description can remain the same as the Widely-Used..., if the actor wishes, but the "Customized indication will be displayed regardless.
checks that the entered text strings do not match any Name or Short Description of any Widely-Used Terms of Agreement
Note: There is an order dependency, Name and Short Description of a Widely-Used Terms of Use Agreement are Read-Only until a modification of it's Long Description has been entered and accepted by the system.  From that point on-ward, the Name and Short Description can be modified by the actor even when there are no additional modifications to the Long Description.


opens the text field containing the text of the agreement and selects "Edit".
    With the Terms of Agreement Text Field displayed Upon selection 
Actor 

1.  The system acknowledges receipt of the Terms of Use


### Assign Dimensions (Categories)


## Images and Wireframes


### Graphic Breakdown of Contribute Content Use Case for Media Commons
![Image](https://github.com/user-attachments/assets/f18e4163-6969-4251-b4d8-68e35207459c)

### Contribute Content Page

## Issues

Need to discuss this:  Note: There is no requirement that the actor specify the license to use/contribute the content, or the terms of use (by others), at the time the content is placed into the Media Commons.  Minutes, even days, may pass before the actor gets all the information entered into the system.  But, the content must not be available for others to use until a License (authorization to contribute), _and_  Terms of Use have been associated with the content (Info-Pending Content becomes Contributed Content?  or Contributed Content becomes Available Content?).

Need discussion on the various "states" content can be in as it progress through this use case.  I've only taken a stab at it.

Does the Ontent Contributor need/want to specify any restrictions to WHO can use the content, e.g. nobody but members of the Alliance?  Nobody outside other trusted networks?

# Implementation Notes
