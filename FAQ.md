#### Can I convert code blocks?

No, it doesn't. As of version 2.2, iSwift recognizes only valid Objective-C programs - something that would normally compile in Xcode.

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

#### Can I convert full projects?

No, not yet. You *convert* though single (independent) files. `#import` statements *will* be converted, but do not actually expect the file to be "imported" - For that reason, you may use the Prefix Header section in the Preferences panel.

![Prefix Header Panel - Screenshot](http://iswift.org/PrefPanelPrefix.png)