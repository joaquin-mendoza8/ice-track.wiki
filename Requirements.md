# General Requirements

_**Graphical User Interface (GUI)**_: ICE TRACK shall utilize a full graphical user interface that provides
multiple, moveable, and sizeable windows. When a user completes all required steps in a transaction and
commits that transaction to the database, ICE TRACK shall respond within 5 seconds.

_**Operational Environment**_: ICE TRACK shall be designed to support multiple users in networked
Windows environment. The initial version may be a single user version, but the database application must
be able to migrate to multi-user/shared environment accessible over a local area network.

_**Security Access**_: Protecting the security of information maintained by ICE TRACK shall depend primarily
on using object-based security. A password shall be required to sign on, and shall be validated by the
system before the user can gain access to it.

_**Roles and Privileges**_: Once validation has taken place, information stored in the system shall determine
which objects a user shall be able to access, by way of pre-assigned roles and privileges, and what actions
he or she shall be able to take on those objects. ICE TRACK shall label all transactions with the user's name
and the date and time.

_**Auto Timeout Logoff**_: To limit the opportunity for unauthorized persons to use signed-on but unattended,
workstations, a signed-on user shall be required to sign off when he or she takes a break, leaves his or her
workstation for an extended period of time, or ends his or her shift. ICE TRACK shall automatically log off
any signed-on user who does not make an input into the system for a user-defined interval (e.g., five
minutes).

_**Single Entry of Information**_: All information maintained by ICE TRACK shall be entered only once.
When information has been entered, it shall be available for use in subsequent ICE TRACK transactions.
(For example, once customer information has been entered, it is available to all other relevant ICE TRACK
functions: order entry, shipment tracking, and trouble ticket management.)

_**Validation of Inputs**_: Information entered into ICE TRACK shall be validated on entry, and identified
errors shall be resolved before additional information can be entered. The system edits necessary to
perform this validation shall be controlled by a combination of user-defined and user-maintained
parameters. A list of possible values for each field of entry will be provided to the operator by pressing the
appropriate key sequence. These values will be user-maintained.

_**Entry and Processing of Names**_: ICE TRACK shall accept and correctly process hyphenated names in any
name component, first, middle, and/or last. ICE TRACK shall also allow name searches using the standard
wild card characters.

_**Modular Design**_: The system shall be modular in design. This is to permit addition of devices to the
system, or the incorporation of new types of devices into the system, as needed. It shall also be possible to
add, upgrade, or replace software modules in the system with relative ease.

_**Data Structure**_: It is to be expected that a customer may be associated with many orders and that an ice
cream product will be associated with multiple orders. It is also expected that an order will contain
multiple entries and may be related to multiple shipments. The system shall be designed, therefore, with
both one-to-many and many-to-many structures, which is consistent with the use of a relational database to
store information.

_**Display Printing**_: It shall also be possible to print any display presented to a user on an ICE TRACK
workstation. Such display printouts shall include all header information, and shall be readable and usable
by anyone familiar with ICE TRACK display and report conventions.

_**Reporting Requirements**_: All printed reports should have the capability of being viewed on the
workstation before printing. Reports should be accessible as a whole or in parts.

_**On-Line Help Function**_: To assist personnel in learning to use ICE TRACK, and to help them solve
problems encountered while using the system, ICE TRACK shall incorporate an on-line help function. To
facilitate access by the ICE TRACK end-user, the on-line help function shall be context sensitive. It shall
also be sufficiently detailed to provide answers to most of the questions asked by ICE TRACK end-users.
The help facility will include overall system functions, transaction descriptions, screen descriptions, and
data fields. Users will have the ability to update the help screens under security control provided by the
system.

* ICE TRACK shall allow a user to ask for and obtain help for each entry or inquiry module or screen, while
the user is in that module or screen. The "help" system shall provide essential information for the module or
screens purpose and usage.

* ICE TRACK shall allow the user to ask for and obtain "help" for each individual field, while the cursor is in
that field, for each entry and inquiry screen. The "help" function shall give the user a brief explanation of
the field requirement(s) for that particular field, including whether the field is mandatory (i.e., data MUST
be entered in the particular field, if applicable).

_**Screens/User Interface**_: The system will be menu driven. There will be standardized movement from
screen to screen without having to return to the main menu. System messages will be standardized.

_**Ability to Access Any Screen**_: ICE TRACK shall allow the user the ability to access any screen with the
minimal use of sub-menuing.

_**Prototype Design / Process**_: All customization, modifications, or new development will be accomplished
using JAD (Joint Application Design) methodology. Prototypes will be utilized to ensure desired
functionality.

_**Control of Information Entry Sequence**_: The system shall control the presentation of data collection
screens and/or menus, and the collection of information. In normal cases, information entry should occur in
a predetermined sequence. For typical cases, a user shall have the ability to select any desired screen to
enter information out of the normal sequence.

_**Error Message**_: If a user attempts to input information out of sequence, or the information entered is
inconsistent with requirements for information entry, the entry shall be rejected, and an error message shall
indicate: 1.) the reason for the rejection, and 2.) the minimum requirements that must be met for the entry
to be accepted.

_**Processing Block Until Error Corrected**_: As an example of the requirement that information be input in
the proper sequence, failure to complete the customer entry shall result in almost all other new order entry
functions failing to work because there is no name record on which to attach information.

_**Control Entry Modification**_: The user shall be able to return to a screen already processed to add optional
information, or to modify information previously entered. As a minimum, return to a screen already
processed shall be accomplished by selecting the desired screen from a menu.

_**Modification Consistency Checks**_: ICE TRACK, nevertheless, shall not allow the modification of
previously entered information that creates inconsistent conditions. For example, a user cannot change a
shipping address after the product has been shipped.

_**User Cancellation of Action Before Completion**_: ICE TRACK shall also allow the user to cancel an action
at any time prior to his or her completion of that action.

_**Restoration of Previous Data**_: Upon determining that the user has canceled an action, ICE TRACK shall
restore any interim information entries the user has made to their status prior to the initiation of the action.