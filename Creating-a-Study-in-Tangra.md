Currently, creating a new study in Tangra is a manual process which requires the investigators to access the admin interface. Hopefully in the future, the investigators can create a study in a much more straightforward manner. However, for now, this is the instruction.

# 1. Create Stage Templates

Each stage is has its own Django template. If you know Django template, then you can easily create a stage template. However, Tangra also has its own templates that you can derive from to make your life much easier. Tangra provides a template which can help you quickly set up a questionnaire. It also has more complex templates for more complicated tasks. These are considerably much harder to use. All Tangra templates provide you with Bootstrap already included and it is suggested here that you continue to use Bootstrap for your template. Here is an example stage template which derives from a provided Tangra template:

    <!-- We are creating a questionnaire here. -->

    <!-- The Tangra template that you derives from -->
    {% extends 'base_stage.html' %}

    <!-- Stuffs here come before the questionnaire -->
    {% block pre_form %}
    <h3>Complete the questionnaire below!</h3>
    {% endblock %}

    <!-- The questionnaire itself. Notice you can simply use HTML form. -->
    {% block form %}
    <div class="form-group">
        <label>Name:</label> <input class="form-contrl" type="text" name="name" />
    </div>
    <div class="form-group">
        <label>Last Name:</label> <input class="form-contrl" type="text" name="last_name" />
    </div>
    <div class="form-group">
        <label>Favourite Animal:</label> <input class="form-contrl" type="text" name="fav_animal" /> <br/>
    </div>
    <div class="form-group">
        <label>Are you a Belieber?</label>
        <div class="radiobox">
            <input type="radio" name="belieber" value="y">Yes<br/>
            <input type="radio" name="belieber" value="n">No<br/>
        </div>
    </div>

    <!-- No need to be worried about the submit button. Tangra template already includes one. -->

    {% endblock %}

Each stage template file is a HTML file. Also make sure that each stage template's name is related to the actual stage as the stage's API name is the same one with the stage template name (albeit without .html).

# 2. Adding the Templates into Tangra

When you are done with the templates, it is time to add it into the Tangra server. To do so, you will need to create a folder inside `tangra/templates/studies/`. You can name the folder in whichever way you want. However, the name of the folder will later be used for many things including a parameters for the public API. So it is a good idea to make sure that the name is related to your study. Once you create the folder, put the stage templates inside that folder.

# 3. Create the Users

If you have not created the users beforehand, then you should create your users now. The users should include the participants as well as the investigators. The participant/investigator distinction will come later on, so you don't need to worry about who will be a participant and who will be an investigator. To create a user, you should access your admin interface which is available here: `<your Tangra url>/admin`.

Once you log into the admin interface, it's time to add your user. On the homepage of the admin interface, click `Add` under `Custom_Auth` and `Users`. Fill out all of the appropriate information. It should be noted that Tangra, as of now, has no interface for the user to change the password. So it's important to create a strong password on this page. It's also important that the person who is creating the password is trustworthy enough not to exploit it.

Once you are done, save the result. Repeat this step until all of the users are created.

# 4. Create the Study on the Database

Although we have the stage files on the server, we still don't have any setting in the database that associated to them. We will associate the files and the database in this step.

To do so, go to the home page of the admin interface, and click on `Add` under `Studies` and `Study`. Now you will be under the general tab. You will notice multiple fields:

* **Study Name:** The human name of the study. Fill it something like, The Study of Mobile Device Usage in Seniors.
* **API Name:** Fill it the folder name where you put the stage template files. THIS IS VITAL!
* **Description:** The human description of the study. Fill it with a short description of the study.
* **Starting Date:** The date when the study start. You must have a date in here or none of the users will be able to access the study.
* **End Date:** The date when the study will end.
* **Investigators:** This is where you deputize a user to become an investigator of the study.

You may note that several fields are ignored, and that's OK. Normally, you don't really need those field anyway. In practice, your stage will likely be a consent form with contents of these fields in it anyway.

Filling these fields do not meant that you are done with creating the study. You will need to perform one more step. So do not leave the current page.

# 5. Create the Stages

Once you filled in all of the fields, click `Stages` tab and you will see a blank stage form with these fields:

* **Stage Name:** The human name of the stage. Although it is a human name, fill it with something terse like "Background."
* **Stage Description:** The human description of the stage. Fill it with something like "A questionnaire asking for your background information."
* **Stage Instruction:** The instructions for the participant to follow. Fill it with something like "Complete the questionnaire webpage."
* **Time to finish session (in days) **: The maximum time to complete the stage. This is an advanced feature that keep track whether the participant is completing the study in time or not. It is important to note that this feature does not kick the participant out of the study if he or she fails to complete the study in time. It simply notes that the participant takes too long to complete the stage. Leave it blank if you do not want to use it.
* **Stage URL**: This is where you associate the stage files with the study. Fill it with the stage template's file name without .html. (So for example, if your stage template's file name is `questionnaire_1.html`, then you should fill this field with `questionnaire`.)
* **Minimum duration before proceeding to next stage (in seconds)**: This is advance feature and requires a well-designed template. If you don't want to use it, fill it with 0. By using other numbers than 0, you are forcing the participant to be in the stage for a certain amount of time. The stage will not reveal its submit button before the time is up.

When you are done with the stage, you can add other stages. When you have created every stage, then save the study.

# 6. Create Study Group

Before moving on, you should know Tangra's special feature: Study Group. Study Group allows participants to be separated into ... well .. groups. Each group can have a different experience. For instance, Group A may complete 5 out of 10 stages while Group B's ordering may be done in a different order than the other groups. To associate a participant with a study, you will need to add a study group.

At the home page of the admin interface, click Add under `Studies` and `Groups`. Then select the study that you want the group to be in. You should also specify the group name. And finally, you can add participants by selecting the available users.

Afterward, click on Stages tab. Here, you can select the stages for the participants to be in. If you do not want this group to complete everything, then simply add the stages that you want the participants to be in. You can also change the ordering around as well. Once you are done, save the group.

If you have other groups that need to be added, repeat this step. When you are done, your study is now ready to go!

# Tips 1: Adding a New Participant

When you want to add a new participant, you must add it by the Study Group - that is, you must use the Study Group interface in step #6 to complete your task. If you add your user in other way, something messy will happen.

