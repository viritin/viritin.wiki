# Current status of Vaadin 8 upgrade

The current status is that upgrade to V8 should be possible, with a similar "compatibility package" as in core, but many of the old features cannot yet be used with "native V8" APIs.

What is done ATM:

* All v7 Field implementations, MGrid and MTable moved to org.vaadin.viritinv7 compatibility package
* Most old tests/examples not verified to work manually, but "ought to be fine"
* Some V8 style field implementations already done (v7 versions also exist for easier migration)
  * ClearableTextField
  * EmailField
  * IntegertField
  * IntegerSliderField
  * LabelField
  * LocaleSelect

# Instructions to upgrade to Vaadin 8 and Viritin 2.x

1. Do basic Vaadin 8 upgrade as suggested in https://vaadin.com/docs. 
1. Upgrade Viritin version to latest 2.x series
1. Also add dependency to org.vaadin:viritin-v7-compatibility:1.0 module, which provides the V7 compatibility packages
1. You'll probably see lot of compilation errors related to MTable/MGrid and various V7 style Field impementations. In all those classes, change viritin related imports from org.vaadin.viritin.** to org.vaadin.viritinv7.**
1. Start using the new feature where you can and contribute for upgrade where ever you can