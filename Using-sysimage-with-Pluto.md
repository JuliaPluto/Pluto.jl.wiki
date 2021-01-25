`Pluto.run()` takes keyword argument `sysimage` which can be used to add sysimage used by each notebook. 

To load the currently loaded sysimage, start pluto using

`Pluto.run(sysimage=unsafe_string(Base.JLOptions().image_file))`