#### Can I convert code blocks?

<del>No, it doesn't. As of version 2.2, iSwift recognizes only valid Objective-C programs - something that would normally compile in Xcode.

Example - This is *not* a "valid program":

```objective-c
NSLog(@"Hello there!");
```

Example - This *is* a "valid program":

```objective-c
@implementation someClass

- (void)someFunction {
    NSLog(@"Hello there!");
}

@end
```
</del>
            
<br/>

As of 2.4, **YES** you can! ;-)

----

#### Can I convert full projects?

No, not yet. You *convert* though single (independent) files. `#import` statements *will* be converted, but do not actually expect the file to be "imported" - For that reason, you may use the Prefix Header section in the Preferences panel.

![Prefix Header Panel - Screenshot](http://iswift.org/PrefPanelPrefix.png)

----

#### Is there an Xcode plugin too?

As of 2.4, **YES** there is! ;-)

Just go to iSwift -> Install Xcode plugin (Only for registered customers) and that's it!

Re-start your Xcode and convert any (single) Objective-C (`*.m` - not `*.h` yet), just by <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd></kbd> or clicking "Convert Objective-C to Swift" (under your **Edit** menu)

**Disclaimer:** Currently, the Xcode plugin is a beta version (or... as "beta" as it gets). Which means things may go wrong. And thus, you'd be advised not to use it - yet - in any production project. Unless you're daring enough and proceed at your own risk. At the bare minimum, what compiles/converts in iSwift *should* convert fine using the Plugin too.  