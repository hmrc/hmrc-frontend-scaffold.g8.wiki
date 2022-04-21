# Using Scaffolds to create new pages

In your service's root directory is a hidden directory `.g8`, which contains all of the scaffolds available for you to use. Each will add a new screen or suite of related screens into your service.

The steps to run a scaffold are as follows:

1. Run the the scaffold - run `sbt` in interactive mode and issue the command `g8Scaffold scaffoldName`, e.g. `g8Scaffold yesNoPage`.  The scaffold will ask you for some inputs and then create the new files required for the page that is being scaffolded - including controller, view, model, form, any relevant tests files and more. 

2. Migrating - after you have used the scaffold to create new files that are needed, you need to `migrate` the scaffold. As g8 scaffolds do not have the ability to edit files (they can only create new ones), there is a separate migration script for all of the scaffolds. This is to be executed after the scaffold has run. To do this, exit out of `sbt` and run the bash script `migrate.sh` in the root directory of your service. This will modify some existing files in the service to add additional detail such as routes and messages.

See below for individual examples for each scaffold type...

## String Page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold stringPage
```

You will then be prompted for: 
```console
 ~ class name [StringPageName]: BusinessName
 ~ maxLength [100]: 100
```

This will create the following files:

* app/controllers/BusinessNameController.scala
* app/forms/BusinessNameFormProvider.scala
* app/pages/BusinessNamePage.scala
* app/viewmodels/checkAnswers/BusinessNameSummary.scala
* app/views/BusinessNameView.scala.html
* generated-test/controllers/BusinessNameControllerSpec.scala
* generated-test/forms/BusinessNameFormProviderSpec.scala
* generated-test/pages/BusinessNamePageSpec.scala
* migrations/BusinessName.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$stringPageName`

### Post migration considerations

Update messages, update validation, add view model to CYA page, URLs, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/stringPage.png" alt="string page example" width="550" height="500"/>

## Yes/No Page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold yesNoPage
```

You will then be prompted for: 
```console
 ~ class name [YesNoPageName]: DoesBusinessMakeSales
```

This will create the following files:
* app/controllers/DoesBusinessMakeSalesController.scala
* app/forms/DoesBusinessMakeSalesFormProvider.scala
* app/pages/DoesBusinessMakeSalesPage.scala
* app/viewmodels/checkAnswers/DoesBusinessMakeSalesSummary.scala
* app/views/DoesBusinessMakeSalesView.scala.html
* generated-test/controllers/DoesBusinessMakeSalesControllerSpec.scala
* generated-test/forms/DoesBusinessMakeSalesFormProviderSpec.scala
* generated-test/pages/DoesBusinessMakeSalesPageSpec.scala
* migrations/DoesBusinessMakeSales.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$yesNoPageName`

### Post migration considerations

Update messages, add view model to CYA page, URLs, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/yesNoPage.png" alt="yes/no page example" width="550" height="500"/>

## Content page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold contentPage
```

You will then be prompted for: 
```console
~ class name [ContentPageName]: BusinessInformation
```

This will create the following files:

* app/controllers/BusinessInformationController.scala
* app/views/BusinessInformationView.scala.html
* generated-test/controllers/BusinessInformationControllerSpec.scala
* migrations/BusinessInformation.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$contentPageName`

### Post migration considerations

Update messages, URL, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/page.png" alt="page example" width="550" height="500"/>

## Multiple questions page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold multipleQuestionsPage
```

You will then be prompted for: 
```console
~ class name [MultipleQuestionsPageName]: BusinessAddress
~ field1Name [field1]: Address Line 1
~ field1MaxLength [100]: 100
~ field2Name [field1]: Postcode
~ field2MaxLength [100]: 7
```

This will create the following files:

### What you get

* app/controllers/BusinessAddressController.scala
* app/forms/BusinessAddressFormProvider.scala
* app/models/BusinessAddress.scala
* app/pages/BusinessAddressPage.scala
* app/viewmodels/checkAnswers/BusinessAddressSummary.scala
* app/views/BusinessAddressView.scala.html
* generated-test/controllers/BusinessAddressControllerSpec.scala
* generated-test/forms/BusinessAddressFormProviderSpec.scala
* generated-test/pages/BusinessAddressPageSpec.scala
* migrations/BusinessAddress.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$multipleQuestionsPageName`

### Post migration considerations

Update messages, Update validation on fields, Add additional fields, Add view model to CYA page, URLs, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/questionPage.png" alt="question page example" width="550" height="500"/>

## Radio button page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold radioButtonPage
```

You will then be prompted for: 
```console
~ class name [RadioButtonPageName]: PlaceOfBusiness
~ title [placeOfBusiness]: What is your primary place of business?
~ option1key [option1]: UK
~ option1msg [Option 1]: UK
~ option2key [option2]: EU
~ option2msg [Option 2]: EU
```

This will create the following files:

* app/controllers/PlaceOfBusinessController.scala
* app/forms/PlaceOfBusinessFormProvider.scala
* app/models/PlaceOfBusiness.scala
* app/pages/PlaceOfBusinessPage.scala
* app/viewmodels/checkAnswers/PlaceOfBusinessSummary.scala
* app/views/PlaceOfBusinessView.scala.html
* generated-test/controllers/PlaceOfBusinessControllerSpec.scala
* generated-test/forms/PlaceOfBusinessFormProviderSpec.scala
* generated-test/pages/PlaceOfBusinessPageSpec.scala
* migrations/PlaceOfBusiness.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$radioButtonPage`

### Post migration considerations

Add any additional radio options, add view model to CYA page, URLs, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/optionsPage.png" alt="options page example" width="550" height="500"/>

## Int page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold intPage
```

You will then be prompted for: 
```console
~ className [IntPageName]:
~ minimum [0]:0
~ maximum [Int.MaxValue]: 100000
```

This will create the following files:

* app/controllers/HowManyEmployeesController.scala
* app/forms/HowManyEmployeesFormProvider.scala
* app/pages/HowManyEmployeesPage.scala
* app/viewmodels/checkAnswers/HowManyEmployeesSummary.scala
* app/views/HowManyEmployeesView.scala.html
* generated-test/controllers/HowManyEmployeesControllerSpec.scala
* generated-test/forms/HowManyEmployeesFormProviderSpec.scala
* generated-test/pages/HowManyEmployeesPageSpec.scala
* migrations/HowManyEmployees.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$intPageName`

###Post migration considerations

Update messages, Update validation, add view model to CYA page, URLs, Navigation.

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/intPage.png" alt="int page example" width="550" height="500"/>

## Date page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold datePage
```

You will then be prompted for: 
```console
~ className [DatePageName]: FirstSale
```

This will create the following files:

* app/controllers/FirstSaleController.scala
* app/forms/FirstSaleFormProvider.scala
* app/pages/FirstSalePage.scala
* app/viewmodels/checkAnswers/FirstSaleSummary.scala
* app/views/FirstSaleView.scala.html
* generated-test/controllers/FirstSaleControllerSpec.scala
* generated-test/forms/FirstSaleFormProviderSpec.scala
* generated-test/pages/FirstSalePageSpec.scala
* migrations/FirstSale.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$datePageName`

### Post migration considerations

Update messages, update validation, add view model to CYA page, URLs, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/datePage.png" alt="date page example" width="550" height="500"/>

## Checkbox page

Firstly, from the route of the project, enter SBTs interactive shell and run : 
```console
g8Scaffold checkboxPage
```

You will then be prompted for: 
```console
~ className [CheckboxPageName]: SalesChannels
~ title [salesChannels]: What sales channels do you use?
~ option1key [option1]: Online
~ option1msg [Option 1]: Online
~ option2key [option2]: In person
~ option2msg [Option 2]: In person
```

This will create the following files:
* app/controllers/SalesChannelsController.scala
* app/forms/SalesChannelsFormProvider.scala
* app/models/SalesChannels.scala
* app/pages/SalesChannelsPage.scala
* app/viewmodels/checkAnswers/SalesChannelsSummary.scala
* app/views/SalesChannelsView.scala.html
* generated-test/controllers/SalesChannelsControllerSpec.scala
* generated-test/forms/SalesChannelsFormProviderSpec.scala
* generated-test/pages/SalesChannelsPageSpec.scala
* migrations/SalesChannels.sh

Secondly, you will then have to exit out of SBTs interactive shell and run:
```console
~./migrate.sh
```

Compilation will now be successful and all unit tests passing - you will be able to view your page at `localhost:$port/$project-name/$checkboxPageName`

### Post migration considerations

Update validation, Add view model to CYA page, URLs, Navigation.

### Example screenshot

<img src="https://github.com/hmrc/hmrc-frontend-scaffold.g8/blob/main/examples/checkboxPage.png" alt="checkbox page example" width="550" height="500"/>