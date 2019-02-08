## Creating our first pipe

1. Go into your new Sesam node

2. Navigate to the "Pipes" view and click "New pipe"

![Pipe creation](https://github.com/simenjorgensen/training/blob/master/pipe%20config%20first%20pipe.PNG)

3. Select System "system:sesam-node" and Provider "crm-person", then click "Replace" to add a pipe configuration from template

4. Change the name of your pipe to "crm-person-myfirstpipe" in the pipe config

5. Click "Add DTL transform" to add a transform property to your config

6. Replace the ```"_id"``` value of the ```["copy"]``` property with ```"*"``` to copy all the input data into the output

7. Hit ctrl + enter to run the config and observe that the all the entities from the input are also in the output

8. Click "Save"

We have now made our first pipe! Feel free to browse the different tabs of this pipe and explore. We can always find the pipe in the pipi list in our "Pipes" view.