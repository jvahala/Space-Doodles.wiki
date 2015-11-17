# Reading FITS files
FITS files are just binary tables. You can use the `astropy.table` package to read them in. The columns behave just like numpy arrays, and you can access them by calling `tablename['colname']`.

So, to read a file called `tab.fits` into a variable `tab`, you'd run:
    
    import astropy.table as table
    tab = table.Table.read('tab.fits', format='fits')

To list the columns, run `tab.colnames`, and to access a column called `'c'`, run `tab['c']`.