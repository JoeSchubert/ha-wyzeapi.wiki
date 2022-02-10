One of the easiest ways that I have found to work on this addon is to use VSCode with a dev container.  This is easily done by setting the environment up using the guide located [here](https://developers.home-assistant.io/docs/development_environment/). You can stop after running script/setup. At this point, you should open VSCode and open the core repo location. It will prompt to install recommended addons, you should do this. Ocne that's done you'll receive a prompt about reopening in a dev-container. Do that and let it build the container. 

Once that is done, fork and clone the [ha-wyzeapi](https://github.com/JoshuaMulliken/ha-wyzeapi) and [wyzeapy](https://github.com/JoshuaMulliken/wyzeapy) repos.

At this point, you'll need to map these repos into the dev-container. To do this, edit core/.devcontainer/devcontainer.json to include the following before the final closing brace (make sure you add a comma after the second to the last closing brace)


>   "mounts": [

>   // Custom configuration directory

>   "source=...path-to-config-directory...,target=${containerWorkspaceFolder}/config,type=bind",

>   "source=...path-to-ha-wyzeapi-repo.../ha-wyzeapi/custom_components/wyzeapi,target=${containerWorkspaceFolder}/config/custom_components/wyzeapi,type=bind",

>   "source=...path-to-wyzeapy-repo.../wyzeapy/src/wyzeapy,target=${containerWorkspaceFolder}/config/custom_libraries/wyzeapy,type=bind",

>    // this is just a hacky map of the above directory to the expected directory within the venv so that things like linting and autocomplete work correctly

>    "source=...path-to-wyzeapy-repo.../wyzeapy/src/wyzeapy,target=${containerWorkspaceFolder}/venv/lib/python3.9/site-packages/wyzeapy,type=bind",

>   ]


Replace the ...path-to-whatever-directory... with your actual paths. The config directory is just a folder to hold any data that will be in the .config directory in the docker container. If you are developing on windows, you have to convert all backslashes in your paths to double backslashes. IE: "\" will become "\\".

At this point, you need to re-open VScode. It should prompt you that it's detected changes to the dev-container and needs to rebuild. Let it. Once it is done you should be able to find the applicable source code to edit at the following paths:

> ha-wyzeapi: config/custom_components/wyzeapi

> wyzeapy: config/custom_libraries/wyzeapy

You'll need to commit changes to them in the original repo directories as the path structure is different than Home Assistant expects, for various reasons. However, the changes you make in VSCode will take effect in their git repos.
