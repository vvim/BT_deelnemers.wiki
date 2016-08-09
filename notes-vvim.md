## in general

* wat als het programma groter wordt? Gaan we de mapper en de modellen dan global maken?
* hoe onze Widget in een groter project inschakelen?
* iemand klikt in deze deelnemers_widget op "doet aanvraag" of "doet transactie", dan moet id van de deelnemer doorgegeven worden naar andere widget

## new widget "aanvragen"

volgende grote stap: maak een widget voor de verschillende aanvragen die binnenkomen, en hoe dit op te volgen

## ideeën voor widget "deelnemers"

* nota's per deelnemer -> extra widget?
* bereken lat en lng van elke deelnemer
* maak extra tabel `t_categorie`, en een `t_deelnemer_aanbod` met kolommen deelnemer_id en categorie_id
* 

on QComboBox:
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
