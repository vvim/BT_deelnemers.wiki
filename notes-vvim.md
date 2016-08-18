## in general

* wat als het programma groter wordt? Gaan we de mapper en de modellen dan global maken?
* hoe onze Widget in een groter project inschakelen?
* iemand klikt in deze deelnemers_widget op "doet aanvraag" of "doet transactie", dan moet id van de deelnemer doorgegeven worden naar andere widget

## new widget "aanvragen"

volgende grote stap: maak een widget voor de verschillende aanvragen die binnenkomen, en hoe dit op te volgen

## ideeën voor widget "deelnemers"

* voor "individu" of "organisatie" radiobuttons, zie: http://www.qtcentre.org/threads/21860-QRadioButton-and-QDataWidgetMapper http://stackoverflow.com/questions/31021852/connecting-radio-buttons-to-qsqltablemodel-via-qdatawidgetmapper-in-qt https://github.com/savolai/qt_qradiobutton_qdatawidgetmapper_example
* nota's per deelnemer -> extra widget?
* bereken lat en lng van elke deelnemer
* maak extra tabel `t_categorie`, en een `t_deelnemer_aanbod` met kolommen deelnemer_id en categorie_id 


### Showing `deelnemer` on a map

see [[Google Maps]]


### QListView

see https://github.com/vvim/BT_deelnemers/issues/1 and [[BTListView]] --> solved


### on QComboBox:
 * https://forum.qt.io/topic/7089/qdatawidgetmapper-qsqlrelationaltablemodel-qcombobox/10

!! `NULL.toInt() == 0` , dus testen op == 0 is onvoldoende!

	http://doc.qt.io/qt-4.8/qt-itemviews-combowidgetmapper-example.html
    mapper->addMapping(typeComboBox, 2, "currentIndex");
    gaat dat ook met ListWidget?


 
    // Set the localized header captions
    /**
    model_deelnemers->setHeaderData(authorIdx, Qt::Horizontal, tr("Author Name"));
    model_deelnemers->setHeaderData(genreIdx, Qt::Horizontal, tr("Genre"));
    model_deelnemers->setHeaderData(model_deelnemers->fieldIndex("title"), Qt::Horizontal, tr("Title"));
    model_deelnemers->setHeaderData(model_deelnemers->fieldIndex("year"), Qt::Horizontal, tr("Year"));
    model_deelnemers->setHeaderData(model_deelnemers->fieldIndex("rating"), Qt::Horizontal, tr("Rating"));
    **/
     //  

##before changing deelnemer

See [commit](https://github.com/vvim/BT_deelnemers/commit/24793c25b5546728c0a18ca13060d670b62b4148): we would like to keep track of whether a user changed some data on a `deelnemer` before switching to the information of another `deelnemer`.

If the user did not change anything: okay, switch to different `deelnemer`. But if the user changed some information: first show a QMessageBox "Save changes first?".

I tried this by keeping a Boolean `deelnemer_information_changed` and use a SLOT() that gets called anytime a QComboBox changes its index or a QListView gets clicked (or QLineEdit's text gets changed, but did not implement that yet). The SLOT() sets the Boolean to `true`. Whenever the user clicks on SAVE, it sets the Boolean to `false`.

So when the user wants to show data from a different `deelnemer`, we test the Boolean.

###What goes wrong?

Just by loading information from a user in the different widgets, the code already automagically calls the SLOT() and thus sets the Boolean to `true`.

Maybe read http://stackoverflow.com/questions/25575540/whats-the-best-way-to-have-qtableview-and-database-in-sync-after-inserting-the ?

Or find out if we can reset the Boolean to `false` once all the data is loaded. Now the SLOT() will work correctly.

###QListView
Second problem: for QListView (BTListView) we should write a new signal to see if an item gets checked/unchecked by the user. The existing slot "clicked" gets activated, even if the user simply clicks on the ListView, they don't even have to change any information. So better to write a new SIGNAL called "informationChecked/unchecked".

This should be easy, just send the SIGNAL every time `m_selectedItemsList` changes.


