## Download Docker Desktop

Docker Desktop is needed to run Voyant Tools. Please download it from the main site here.

[https://www.docker.com/](https://www.docker.com/)

![image](https://github.com/user-attachments/assets/5f9df705-b9d1-4062-bf33-4c756a0271b5)

Hover over the above-highlighted button and select the platform you are working on. Once downloaded install and run the program.

## Setup Docker Desktop

During the first launch, you will be asked to create an account. This is optional, you do not need an account to download and run a container. For now, you can select skip to avoid the creation of an account.

![image](https://github.com/user-attachments/assets/f23a19e1-a36e-46c9-b53a-a57e3b1cbae3)

You can also skip the welcome survey that comes after.

![image](https://github.com/user-attachments/assets/89b4066d-9ea6-4514-b535-6ce664a38ff5)

## Download the Image

Once you come to the main dashboard you can search for the Voyant image.

![image](https://github.com/user-attachments/assets/32fed0b7-2960-41d2-8544-4a9d2eff0f9a)

Type “voyanttools/voyanttools” in the search bar, the select “pull” from the image the comes up.

![image](https://github.com/user-attachments/assets/066a062b-2af8-48b8-8ee4-b10331baf1f0)

Give the program a little time to process. Then click “images” in the left bar. 

![image](https://github.com/user-attachments/assets/1b00816d-9064-46cd-83ba-a1057a6c904a)

Once the image has completed downloading, you will see it appear as one of your local images. To run this image click the “play” button next to it.

## Configure the Image

![image](https://github.com/user-attachments/assets/a6737834-d184-4d65-93ed-aef1b79a3246)

After clicking play, click the arrow next to “Optional Settings” to get the above dialogue. For now the only setting we need to set is the “Host port”. Set it to “8080” and then click the “Run” button.

Docker will immediately send you to the running container and its logs. Ignore this output for now, and click on the URL at the top.

![image](https://github.com/user-attachments/assets/22ef90da-4917-40dc-b6de-82a3c4c4cb3b)

This will open up a web page with your copy of Voyant running.

![image](https://github.com/user-attachments/assets/df3ac867-c038-4f7c-844b-b0ca5efcf8b5)

Now, continue to use it in the same way as you would the hosted version.

## Shutting the Container Down

To shut down the container, click on the “Containers” tab in the left column. Then find our container in the running containers list and click the “stop” button.

![image](https://github.com/user-attachments/assets/80013c0a-29cf-4d10-8e70-c699880448d8)

After doing so, the container will no longer be running.

## Optional: Setting up Volume

Launching the container using the above directions does not allow the container to save any of its data. If you shut down the image, your data could be lost. In order to properly set up data storage we need to configure a “Volume”.

To do this select “Volumes” in the left columns. Then select “Create a volume”.

![image](https://github.com/user-attachments/assets/9df16750-6b55-420e-bcac-2e7f47196c9a)

![image](https://github.com/user-attachments/assets/9ba88058-7bda-480a-8183-12ec1cc6bca3)

Finally, give your volume a memorable name and select the Create button. Remember the name, we will need it later.

## Advanced Image Configuration

Now return to the “Images” tab and press play on the image again.

Here we can set some additional properties.

![image](https://github.com/user-attachments/assets/f0eae0c2-6eff-42c2-93af-807295f08338)

To set up the volume we need to add the volume name to the “Host path” section. We also need to add the string “/voyant-data” to the container path. Both need to be set in order for the volume to work correctly.

We can also set the container name here. Setting this will give the container in the “containers” tab a name, and make it easier to recognize.

Finally, for advanced users, we can modify Java runtime options by adding environment variables in the final section. However, doing so is beyond the scope of this tutorial.

Press run when you are done.

Once complete you will see the new container in the “containers” tab.

![image](https://github.com/user-attachments/assets/3368e689-a9e2-41bb-9996-9716eda05fae)

Notice how the second container has the name that we entered during setup. It is the one with persistent storage. The other container does not and can be deleted by clicking on the trash icon on the right.

That is all for now.