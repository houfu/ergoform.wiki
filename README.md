
ErgoForm
========

### "I think I am a form, therefore I am a form."

Ergoform is a framework for writing the layout of a form in a readable manner, which is then parsed into a HTML5 form. Using a syntax that is familiar to JSON, Ergoform hopes to make form writing immediately straightforward, and immediately powerful at the same time.

#### How does Ergoform work?

**Easy as pie.** Writing a line that looks like this `"input-box": "Enter a name here"` will simply give you an input box labelled "Enter a name here". Every form item has a shortcut like this, meaning you can write a form in minutes!

**Simplicity can give way to power**. `"input-box": {"label": "Enter your email here", "help": "Letting us have your email will enable us to contact you if we have to!", "inputType": "email"}` will give you an input box labelled "Enter your email here", a little help message underneath it and a HTML5 input box that accept email addresses!

**Mix the simple with the powerful.** There is nothing stopping you from having several items, each in their express and full form.

```
"text-header": "My Ergoform"
"input-box": "Enter a name here"
"input-box": {"label": "Enter your email here", "help": "Letting us have your email will enable us to contact you if we have to!", "inputType": "email"}
"submit-button": "Submit" 
```

#### FAQ

1.  **What is the current status of the Project?** At Ergoform version 0.8.1, the project is in Alpha. I am currently working on an Angular implementation of the Ergoform, so this is pretty half-baked at the moment. For now, the base library is complete for a basic implementation, and I would like to work on this before adding any new features.
    
2.  **Why Ergoform?** I found myself repeatedly tying html code for my forms. It's painful, tiresome, inconsistent and very difficult to maintain. Splitting the form to its business logic and its presentation will also help to make forms easier to test and troubleshoot.
    
3.  **Can I contribute?** To a half-baked project? I will read issues and fix bugs with the current library, but feature requests and opinions will have to wait. It's gotta walk before it can fly. =P

## Index

### External modules

* ["spec/CheckBox.spec"](modules/_spec_checkbox_spec_.md)
* ["spec/HorizontalLine.spec"](modules/_spec_horizontalline_spec_.md)
* ["spec/Input.spec"](modules/_spec_input_spec_.md)
* ["spec/Options.spec"](modules/_spec_options_spec_.md)
* ["spec/SelectBox.spec"](modules/_spec_selectbox_spec_.md)
* ["spec/SelectItem.spec"](modules/_spec_selectitem_spec_.md)
* ["spec/SubmitButton.spec"](modules/_spec_submitbutton_spec_.md)
* ["spec/TextBox.spec"](modules/_spec_textbox_spec_.md)
* ["spec/TextCollapse.spec"](modules/_spec_textcollapse_spec_.md)
* ["spec/TextHeader.spec"](modules/_spec_textheader_spec_.md)
* ["spec/ergoform.spec"](modules/_spec_ergoform_spec_.md)
* ["spec/utils.spec"](modules/_spec_utils_spec_.md)
* ["src/classes/ContentItems/Alert"](modules/_src_classes_contentitems_alert_.md)
* ["src/classes/ContentItems/HorizontalLine"](modules/_src_classes_contentitems_horizontalline_.md)
* ["src/classes/ContentItems/Semantic"](modules/_src_classes_contentitems_semantic_.md)
* ["src/classes/ContentItems/TextBox"](modules/_src_classes_contentitems_textbox_.md)
* ["src/classes/ContentItems/TextCollapse"](modules/_src_classes_contentitems_textcollapse_.md)
* ["src/classes/ContentItems/TextHeader"](modules/_src_classes_contentitems_textheader_.md)
* ["src/classes/IsItem"](modules/_src_classes_isitem_.md)
* ["src/classes/Item"](modules/_src_classes_item_.md)
* ["src/classes/MetaItems/Options"](modules/_src_classes_metaitems_options_.md)
* ["src/classes/ModelItems/CheckBox"](modules/_src_classes_modelitems_checkbox_.md)
* ["src/classes/ModelItems/InputBox"](modules/_src_classes_modelitems_inputbox_.md)
* ["src/classes/ModelItems/InputTypes"](modules/_src_classes_modelitems_inputtypes_.md)
* ["src/classes/ModelItems/IsModel"](modules/_src_classes_modelitems_ismodel_.md)
* ["src/classes/ModelItems/SelectBox"](modules/_src_classes_modelitems_selectbox_.md)
* ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpress"](modules/_src_classes_modelitems_selectboxexpress_selectboxexpress_.md)
* ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressLexer"](modules/_src_classes_modelitems_selectboxexpress_selectboxexpresslexer_.md)
* ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener"](modules/_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.md)
* ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressParser"](modules/_src_classes_modelitems_selectboxexpress_selectboxexpressparser_.md)
* ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor"](modules/_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.md)
* ["src/classes/ModelItems/SelectItems/SelectItem"](modules/_src_classes_modelitems_selectitems_selectitem_.md)
* ["src/classes/ModelItems/SelectItems/SelectItemsLexer"](modules/_src_classes_modelitems_selectitems_selectitemslexer_.md)
* ["src/classes/ModelItems/SelectItems/SelectItemsListener"](modules/_src_classes_modelitems_selectitems_selectitemslistener_.md)
* ["src/classes/ModelItems/SelectItems/SelectItemsParser"](modules/_src_classes_modelitems_selectitems_selectitemsparser_.md)
* ["src/classes/ModelItems/SelectItems/SelectItemsVisitor"](modules/_src_classes_modelitems_selectitems_selectitemsvisitor_.md)
* ["src/classes/ModelItems/SubmitButton"](modules/_src_classes_modelitems_submitbutton_.md)
* ["src/classes/utils"](modules/_src_classes_utils_.md)
* ["src/index"](modules/_src_index_.md)
* ["src/parser/ErgoForm"](modules/_src_parser_ergoform_.md)
* ["src/parser/ErgoFormLexer"](modules/_src_parser_ergoformlexer_.md)
* ["src/parser/ErgoFormListener"](modules/_src_parser_ergoformlistener_.md)
* ["src/parser/ErgoFormParser"](modules/_src_parser_ergoformparser_.md)
* ["src/parser/ErgoFormVisitor"](modules/_src_parser_ergoformvisitor_.md)
* ["src/parser/ItemFactory"](modules/_src_parser_itemfactory_.md)

---

