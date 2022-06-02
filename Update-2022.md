# Updates implemented in 2022
* An extra OAR has been added to the evaluation
* The UI is updated after each calculation on a 4D phase
* If a 4D phase has no structure set, it will be created and the BODY structure is automatically copied from he main structure et to the 4D phase.
* The overwritten structures can now be both copied to the 4D phases and overwritten at the same time.
* The course name is added to the combo box, making it easier to determine which plan is selected
* The "edit patient" line has been moved to the button where the editations are made.

# Workflow
* Open a treatment plan and place it in a new course. It is a good idea to have unique names for each phase image, however not necessary.
* Run the script ...\Evaluering4D_v3.esapi.dll.
* Choose the treatment plan in the dropdown menu and press Select plan.
* Define CTV1, CTV2 and Spinal cord and define the prescribed dose to the CTVs and the evaluation dose to the OAR. This part can also be completely skipped.
* Chose which 3D images that is to be used for each phase in the dropdown-menus under 4D image.
* Press Evaluate: Select images if there already exists plans on the phases and you only wish to evaluate.
** Select the plans for each phase and press Evaluate: Evaluate plans.
* Press Create and evaluate: Select images if the plan has to be copied to each phase and calculated.
** Use Create and evaluate: Prepare images to select the same calibration curve and structure overwrites as the main CT. The couch structures must be copied to every phase beforehand, the script will only perform the overwrite if the structures exist. This step can be skipped.
** Press Create and evaluate: Create plans. All plans are now calculated. This can take a while, and the interface will freeze. Have patience. It seems VMAT plans are extremely slow. Go get some coffee.
* Use Export DVHs to export DVHs. They will be exported for all structures and for the robust scenarios of the main plan.
* The section Errors and messages will write out messages and/or errors.
* Close the window manually. If there are new plans calculated they have to be saved by the user in the main Eclipse window.

![Evaluering4D](https://user-images.githubusercontent.com/23094582/165740315-652fde94-0301-43d9-829a-0284110e4881.png)

#  Tips, tricks and known issues
* VMAT plans are very slow.
* Only the two buttons Create and evaluate: Prepare images and Create and evaluate: Create plans' will write to the database.
* If AcurosPT is used, the plans will only be copied and not calculated if there is no materials table selected.
* When 4D phases are automatically found the DCPT specific strings are used. These are defined in the method: SelectPlan_Click.