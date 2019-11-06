### Interpolation methods in TATSSI

[xarray](http://xarray.pydaya.org/stable)

TATSSI stores the time series objext in a Python [xarray](http://xarray.pydata.org/en/stable/>), xarrays allows differnt interpolation methods using the [interpolate_na](http://xarray.pydata.org/en/stable/generated/xarray.DataArray.interpolate_na.html) class method.

* When the interpolation is ```linear``` xarray uses the [numpy interpolation linear method](https://docs.scipy.org/doc/numpy/reference/generated/numpy.interp.html)

* For all other interpolation methods xarray uses [SciPy](https://docs.scipy.org/doc/scipy-1.0.0/reference/tutorial/interpolate.html)

* For ```nearest```, ```zero```, ```slinear```, ```quadratic```, ```cubic``` xarray uses the [inter1d](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html) class method.

* For ```krog```, ```pchip```, ```spline```, and ```akima``` xarray uses the corresponding scipy.interpolate class method:
  * [krog](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.interpolate.KroghInterpolator.html)
  * [pchip](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.interpolate.PchipInterpolator.html#scipy.interpolate.PchipInterpolator)
  * [spline](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.interpolate.spline.html)
  * [akima](https://docs.scipy.org/doc/scipy-1.0.0/reference/generated/scipy.interpolate.Akima1DInterpolator.html)
* For ```quadratic``` or ```cubic``` xarray will use the [interp1d](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.interpolate.interp1d.html) class method as well.

