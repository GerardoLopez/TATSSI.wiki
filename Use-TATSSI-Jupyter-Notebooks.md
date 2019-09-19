# Run TATSSI Jupyter Notebooks as a service

## Run the Jupyter Notebook service
* Login into the worksation where TATSSI is installed, for instance: spr-01.conabio.gob.mx
* Go to the folder where the notebooks are, e.g.:

```cd ~/Projects/TATSSI/TATSSI/notebooks/```

* Run the Jupyter Notebook
In order for multiple users to use the TATSSI Jupyter Notebooks we need to run the service indicating that it can be accessed from multiple computers (with different IP addresses) and that we don't need a web browser on the local machine. Run the following command:

```jupyter notebook --ip='*' --no-browser```

This will start the service in the default port (8888), you can then access the Notebooks on any browser on the local machine or another one by going to the following url and writing the password needed:

[http://spr-01.conabio.gob.mx:8888](http://spr-01.conabio.gob.mx:8888)

You can type ```CTRL+C``` to terminate the service. It'd be a good idea to start the service and send it to background to ensure that if you logout or close the terminal where the Notebook started you can still use the service:

```nohup jupyter notebook --ip='*' --no-browser &```

In order to stop the service:

```jupyter notebook stop 8888```

Once in the Jupyter Notebook ```Files``` tab, it would be a good idea to duplicate the Notebook you want to use, then click on it and start having fun!

