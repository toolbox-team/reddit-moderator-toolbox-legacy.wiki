This will one day contain an entire style guide, but for now it is just notes so we don't forget about them when we write the actually guideline. 

### When you need to store variable in elements use the data-<name> attribute. 

Example: 

      <span class="whatever" data-variablename="your important data">hi!</span> 

You should **not** use classes and ids for this. 

### use single quotes for all javascript stuff and double quotes for html in variables. 

Example:

     var variable = '<div class="class">content</div>' 

This is purely style based, but it is nice if it is the same everywhere. 

### If statements longer than one line need to be bracketed. 

Allowed:

    if (notEnabled) return;

Not allowed:

    if (notEnabled)
        return;

Bear food:

    if (notEnabled)
        return;
    else
        run();

If you make it two lines without brackets you **will** be fed to the bear. 

#### jQuery variables should be preceded by $

You should clearly mark variables which contain jQuery objects by preceding the name with "$". For example, in Mod Button, we have `$popup`, which is a jQuery object referencing the current `.mod-popup` object.


### objects should only be converted jQuery objects once. 

Bad:

    foo.each(function() {
        $(this).jqueryBar();
        $(this).jqueryBaz();
        this.nativeBar()
    });

This converts the object to a jquery object twice.

Good:  

    foo.each(function() {
        $this = $(this);
        $this.jqueryBar();
        $this.jqueryBaz();
        this.nativeBar();
    });