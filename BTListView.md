See https://github.com/vvim/BT_deelnemers/commit/cd0524b6050714ee1d876c8b9854e5f09af64a52

---

The database contains the columns "doelgroep" and "domain", both containing a list of IDs that should be selected in the view. The original idea was to use a QMultiComboBox (see code elsewhere) , but maybe a QListView could be a more simple implementation.

In the branche [issue1-overrideQListView](https://github.com/vvim/BT_deelnemers/tree/issue1-overrideQListView) we implemented **BTListView**, overriding the standard `QListView` so that we can implement the function `selectedIndexes()` as mentioned in [issue #1](https://github.com/vvim/BT_deelnemers/issues/1) .

We have mapped and linked the database with this BTListView, the problem we are facing now is to **select multiple items** in BTListView. The standard way is to use `listview->setCurrentIndex()` but this cannot Multiple Select:  the db can contain several IDs, but at the moment only 1 ID gets selected instead of all. Maybe the
problem lies with `this->setCurrentIndex(this->model()->index( i, 1));` at line 97 in [btlistview.cpp](https://github.com/vvim/BT_deelnemers/commit/cd0524b6050714ee1d876c8b9854e5f09af64a52) ?
Maybe we can check the items instead of selecting them? Could be more userfriendly as well.

We now have several options:

* make items in BTListView checkable, now check the mentioned items instead of selecting them (seems more userfriendly as well)
* use a QMultiComboBox
* do not mention "doelgroep" or "domein" in our main widget, but make them accessible through a separate dialog? This might also improve the readability of the BT_deelnemers_widget.

##Reading
* http://stackoverflow.com/questions/25868651/qlistview-setcurrentindex-not-working
* http://stackoverflow.com/questions/6249668/how-do-i-set-the-selected-item-in-a-qlistwidget
* http://www.qtcentre.org/threads/47119-checkbox-on-QListView
* http://stackoverflow.com/questions/31163516/qlistview-item-with-checkbox-selection-behavior
* http://www.walletfox.com/course/qtcheckablelist.php (override model?)
* https://forum.qt.io/topic/15106/qtableview-and-checkable-data/

Base code for QSqlTableModel:
* https://apt-browse.org/browse/debian/wheezy/main/amd64/libqt4-dev/4:4.8.2+dfsg-11/file/usr/include/qt4/QtSql/qsqltablemodel.h
* http://cep.xray.aps.anl.gov/software/qt4-x11-4.8.6-browser/d0/dab/qsqltablemodel_8cpp_source.html
