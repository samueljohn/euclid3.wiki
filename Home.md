Some ideas for this library:

- [ ] Add support methods that allow to plot geometric objects (plane, sphere) with matplotlib.
    - [ ] Investigate if it is possible to provide a mpl extension such that it is then magically possible to `ax.add(Plane3(p1, p2, p3))` 
- [ ] Numpy compatibility. Are the classes in euclid3 iterable?
    - [ ] Check if some operations could perhaps be done with numpy.
    - [ ] Is numpy slower? However, numpy provides broadcasting and such nice things.
- [ ] More tests
- [ ] Not sure if I like the swizzle stuff. At least the implementation looks bloated.