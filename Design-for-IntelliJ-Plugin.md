# IntelliJ plugin for ts-error-translator

## Objectives
Currently the ts-error-translator can be accessed from the web or as as vscode plugin.
The purpose of this plugin is to allow intellj users to get clear and simple explanations for typescript errors as an integrated part of their work environment.

## UI
In intelliJ, typescript errors are shown in the problems tab (see screenshot) 

![image](https://user-images.githubusercontent.com/1194087/178105138-7ba269e3-4774-4bd2-a135-ac564e5b6774.png)

When you right click on an error, there is a menu. 

![image](https://user-images.githubusercontent.com/1194087/178105322-381df266-5f5f-4ea3-bc3c-b36da0018653.png)

We would like to add a tooltip 'Explain TypeScript Error' if we have a translation for this error.

## Implementation
### Getting the translations
The error translations .md files are located in ts-error-translator/tree/main/packages/engine/errors.
The plugin could periodically download those files and serialize their content.

### Hooking into IntelliJ
We need to create a simple intelliJ plugin, following a [tutorial](https://plugins.jetbrains.com/docs/intellij/creating-plugin-project.html).
Then, inside plugin.xml , add to <actions> :

    <action id="tserroraction" class="class.tstranslator.Toolbar" text="tserroraction" description="TS error action">
         <add-to-group group-id="ProblemsView.ToolWindow.TreePopup" anchor="last"/>
    </action>

We also need to override the action of the toolbar.

We need to define a toolbar class:    
        public class Toolbar extends AnAction implements CustomComponentAction

And inside we need to override the actionPerformed method:

        @Override
        public void actionPerformed(AnActionEvent e) {
            String errMsg = e.getData(DataKey.create("selectedItem")).toString();
            String errDesc = getTsErrTranslation(extractIdFromErrMsg(errMsg));

            if (Messages.showDialog(errDesc,
                 "TS Error Translation Plugin",
                 new String[]{CommonBundle.getOkButtonText()}, 0, Messages.getQuestionIcon()) == Messages.OK) {
            }
        }
     
