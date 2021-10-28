# Gtk.Table is deprecated for Gtk.Grid

This is turning out to be a challenge, and and sure there is probably a better way than what I am doing.

Many options have been removed.

## conntest.py

First place to try to convert was conntest.py.

The online articles suggested that all I really needed to do was change the parameters to
the grid.attach from the table.attach as below.

```python
            #           w    l  t    r-l+1  b - t + 1
            grid.attach(label, 0, row, 1, 2)
            #              w    l  r  t    b      x opt
            # table.attach(lab, 0, 1, row, row+1, Gtk.AttachOptions.SHRINK)
   ...
            grid.attach(spin_button, 1, row, 2, 2)
            # table.attach(val, 1, 2, row, row+1, Gtk.AttachOptions.SHRINK)

```
That did not work well.   All the rows ended up pretty much overlaid and unreadable.
By some trial and error, I determined that adding "grid.set_row_spacing(30)" made things look readable.

Some more investigation showed that the height of a spin_button for me was 27, which is why it worked.

But that is also a problem, as that height is determined by the current font that I am using, and I am not sure what that would be on someone else's system.

So the solution seems to be to set the spacing based on the size of the widgets in the grid, something that Gtk.Table is able to do for you.

I am sure that there must be a better way, but this is what I ended up with:
```python
        height = 0
        grid = Gtk.Grid()
        grid.set_column_spacing(3)

        for name, start_value, increment, max_value in gridspec:
            label = Gtk.Label.new(name + ":")
            label.show()
            if not height:
                label_height = max(label.get_preferred_height())
            #           w    l  t    r-l+1  b - t + 1
            grid.attach(label, 0, row, 1, 2)
            #              w    l  r  t    b      x opt
            # table.attach(lab, 0, 1, row, row+1, Gtk.AttachOptions.SHRINK)

            spin_button = Gtk.SpinButton.new_with_range(increment,
                                                        max_value,
                                                        increment)
            spin_button.set_digits(0)
            spin_button.set_value(start_value)
            spin_button.connect("value-changed", set_value, name)
            spin_button.show()
            if not height:
                sb_height = max(spin_button.get_preferred_height())
                height = max(label_height, sb_height)
                # Row spacing of the widgets appears to be based on font
                # that is being rendered, so we need to look it up and
                # then add one more to make it look good.
                # This seems to work only when all rows will be the same
                # height.
                grid.set_row_spacing(height + 1)

            grid.attach(spin_button, 1, row, 2, 2)
            # table.attach(val, 1, 2, row, row+1, Gtk.AttachOptions.SHRINK)

            set_value(spin_button, name)

            row += 1
        return grid
```
## formgui.py

The conntest.py seemed simple enough, but it turns out setting the grid spacing only works if you have a table where
all your rows and columns are uniform.   Not the case for formgui.

I still have not figured out a solution for this.

So far it looks like I have to do a lot of calculations to determine which row and column to attach a widget to in order to keep them from overlapping.   Setting the row and column spacing more than 1 when doing that seems to really distort the output.

```python
        grid = Gtk.Grid.new()
        grid.set_row_spacing(1)
        grid.set_column_spacing(1)

        src_label = Gtk.Label.new(_("Source Callsign"))
        src_label.show()
        # Don't have preferred width, height until show is called.
        src_label_width = max(src_label.get_preferred_width())
        label_height = max(src_label.get_preferred_height())

        srcbox = Gtk.Entry()
        srcbox.set_text(self.get_path_src())
        srcbox.set_editable(False)
        srcbox.show()
        self._srcbox = srcbox
        srcbox_width = max(srcbox.get_preferred_width())
        box_height = max(srcbox.get_preferred_height())
 
        lab_offset = int((box_height - label_height)/2)
        dst_label = Gtk.Label.new(_("Destination Callsign"))
        dst_label.show()
        dst_label_width = max(dst_label.get_preferred_width())
        dstbox = Gtk.Entry()
        dstbox.set_text(self.get_path_dst())
        dstbox.show()
        self._dstbox = dstbox
        dstbox_width = max(dstbox.get_preferred_width())
        label_width = max(src_label_width, dst_label_width)
        grid.attach(src_label, 0, 0, label_width, 2)
        dstbox_width = max(dstbox.get_preferred_width())
        label_width = max(src_label_width, dst_label_width)
        grid.attach(src_label, 0, 0, label_width, 2)

```
This does not quite work with text input boxes that Gtk.Table would expand to fill the window.
Instead I get a small entry box.

So this part is still a work in progress.

And testing it with anything other than e-mail.xml on my test fork is crashing.

## config.py

Still have not got to this.  Hoping that it will be more like conntest.py

 
