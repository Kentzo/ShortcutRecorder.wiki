**The problem:**
If a user tries to set shortcut that already in use, it's handled before warning message is shown.

**The solution:**
Pause PTHotKeyCenter when shortcut recorder cell becomes the first responder and resume when it resigns the first responder.

Here is the subclass that demonstrates this:

    @interface IKRecorderControl : SRRecorderControl

    @end

    @implementation IKRecorderControl

    - (BOOL)becomeFirstResponder
    {
        BOOL isBecome = [super becomeFirstResponder];
        if (isBecome)
            [[PTHotKeyCenter sharedCenter] pause];
        return isBecome;
    }

    - (BOOL)resignFirstResponder
    {
        BOOL isResigned = [super resignFirstResponder];
        if (isResigned)
            [[PTHotKeyCenter sharedCenter] resume];
        return isResigned;
    }

    - (BOOL)performKeyEquivalent:(NSEvent *)anEvent
    {
        BOOL result = [super performKeyEquivalent:anEvent];
        if (result)
            [[self window] makeFirstResponder:nil];
        return result;
    }

    @end