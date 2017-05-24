<h1>Введение</h1>
Всем привет! Хочу поделиться с вами двумя способами, как можно и нужно создавать модели данных для виджетов типа <em>QComboBox</em> в Qt. В конце статьи будет показано решение, для заполнения комбобокса из БД, одной строкой кода.
<cut/>
<h1>Способ №1. Полностью ручное создание модели</h1>
<p>Все модели данных в Qt должны быть наследниками от <em>QAbstractItemModel</em>. Лично в моей практике комбобоксы всегда отображали перечисление из SQL базы данных. Это были пол, страна, национальность и некоторые другие списки, из которых пользователю нужно было выбрать один пункт. Поэтому, при создании модели, у меня всегда было две параллельных задачи:
<ol>
	<li>Как сформировать человекочитаемые названия пунктов пользователю?</li>
	<li>Как связать читаемые пункты с ключами, которые надо писать в БД?</li>
</ol>
На всякий случай поясню разницу, если кому не понятно. Первый пункт это человекочитаемое название пункта. В моём примере комбобокс для выбора национальностей. Там будут слова типа "Russian", "Belgian", "Norwegian" и т.п. То что пользователь программы увидит на экране. Второе это то что программа будет записывать в базу данных. Условно "служебное значение". В моём примере в базу пишется строка типа: "russian", "belgian", "norwegian". Это позволяет менять видимые пользователю названия пунктов без лишних хлопот. Например, дали вам задание уменьшить ширину комбобокса, за счёт сокращения названий национальностей. Вам надо показывать не "Russian", а "Rus.". В этом случае вы спокойно меняете текст выводимый для пользователя и закрываете задачу. Если же в базу писать прямо то что видно в комбобоксе. Изменние "Russian" -> "Rus." заставит писать процедуры для базы данных. С целью перевода старых имен в новые. Что бы не потерялись уже выбранные национальности в базах конечных пользователей. Короче два описанных названия(человекочитаемое, служебное) для каждого пункта. Это хорошая практика создания поддерживаемого кода.
</p>
<p>Для реализации замысла. Первым делом надо посмотреть какие из методов <em>QAbstractItemModel</em>, вы <strong>обязаны</strong> определить у себя:
<ul>
	<li>QModelIndex QAbstractItemModel::index(int row, int column, const QModelIndex & parent = QModelIndex()) const</li>
	<li>QModelIndex QAbstractItemModel::parent(const QModelIndex & index) const</li>
	<li>int QAbstractItemModel::columnCount(const QModelIndex & parent = QModelIndex()) const</li>
	<li><strong>int QAbstractItemModel::rowCount(const QModelIndex & parent = QModelIndex()) const</strong></li>
	<li><strong>QVariant QAbstractItemModel::data(const QModelIndex & index, int role = Qt::DisplayRole) const</strong></li>
</ul>
Т.е. здесь перечислены "полностью виртуальные"("pure virtual") методы. Казалось бы самым странным  придётся реализовывать <em>columnCount()</em>. Т.к. очевидно что колонка одна. Потом <em>index()</em> и <em>parent()</em> выглядят как то избыточно, на фоне простой линейной структуры данных(список). Они нужны больше для построения иерархических моделей типа деревьев для <em>QTreeView</em>. Поэтому, что бы не выдумывать себе лишнюю работу, было решено наследовать класс модели от <em>QAbstractListModel</em>, который тоже годен в нашем случае. И требует реализовать только два последних("pure virtual") метода из списка.
</p>
Таким образом, для комбобокса выбора национальности. Получается следующая реализация модели:
    
```cpp

// nationalitymodel.h
// #pragma once
#include <QAbstractListModel>

class NationalityModel : public QAbstractListModel
{
	Q_OBJECT

	typedef QPair<QVariant, QVariant> DataPair;
	QList< DataPair > m_content;

public:
	explicit NationalityModel( QObject *parent = 0 );
	virtual QVariant data( const QModelIndex & index, int role = Qt::DisplayRole ) const;
	virtual int rowCount( const QModelIndex & parent = QModelIndex() ) const;
};

// nationalitymodel.cpp
#include "nationalitymodel.h"

NationalityModel::NationalityModel(QObject *parent) :
	QAbstractListModel(parent)
{
	m_content << qMakePair( DataPair::first_type(), DataPair::second_type( "" ) )
			<< qMakePair( DataPair::first_type( "Russian" ), DataPair::second_type( "russian" ) )
			<< qMakePair( DataPair::first_type( "Belgian" ), DataPair::second_type( "belgian" ) )
			<< qMakePair( DataPair::first_type( "Norwegian" ), DataPair::second_type( "norwegian" ) )
			<< qMakePair( DataPair::first_type( "American" ), DataPair::second_type( "american" ) )
			<< qMakePair( DataPair::first_type( "German" ), DataPair::second_type( "german" ) );
}

QVariant NationalityModel::data( const QModelIndex &index, int role ) const
{
	const DataPair& data = m_content.at( index.row() );
	QVariant value;

	switch ( role )
	{
		case Qt::DisplayRole:
		{
			value = data.first;
		}
		break;

		case Qt::UserRole:
		{
			value = data.second;
		}
		break;

		default:
			break;
	}

	return value;
}

int NationalityModel::rowCount(const QModelIndex &/*parent*/) const
{
	return m_content.count();
}

// addressbookmainwindow.cpp. В конструкторе формы, где будет использоваться модель ( AddressBookMainWindow::AddressBookMainWindow() )
ui->nationalityCombo->setModel( new NationalityModel( this ) );
```
    
<img src="https://habrastorage.org/web/134/8e3/fbc/1348e3fbcae944a7a054e8d5b8b8ce4d.png"/>
<p>
Все значения пунктов комбобокса, просто записываються в <em>QList&lt; DataPair &gt m_content;</em>. И потом выдаются при обращении комбобокса к функции <em>NationalityModel::data()</em>. Начинающим важно понимать. Не программист явно вызывает эту функцию в своём коде. А комбобокс обращается к данной функции когда ему надо! Ваша задача, что бы функция отдавала эти актуальные данные по запросу.</p>
<em>NationalityModel::data()</em> вызывается с двумя параметрами. Как того требует простотип <em>QAbstractItemModel::data()</em>:
<ul><li><strong>const QModelIndex &index</strong>. Объект содержащий номер строки, колонки и ссылку на родительский <em>QModelIndex</em>. Т.е. QComboBox сообщает место(позицию) пункта, для которого запрашиваются данные. В нашем случае актуален только номер строки. Остальные параметры внутри <em>&index</em> только для совместимости с другими моделями, типа <em>QTreeView</em> и <em>QTableView</em>. Поэтому наша функция запрашивает пару, "читаемое" и "служебное" значения <em>(DataPair)</em> только для данной строки. Хранящиеся в списке возможных значений <em>(m_content).</em> </li>
<li><strong>int role</strong>. В этом параметре <em>QComboBox</em> сообщает, какого рода данные нужны(какая роль). В нашем случае "читаемое" значение это <em>Qt::DisplayRole</em>, а "служебное" <em>Qt::UserRole</em>. </li>
</ul>
<p>
За один вызов <em>NationalityModel::data()</em> возвращаются данные одной роли для одной, конкретной строки в списке.
</p>
<p>Если обратится к <em>enum ItemDataRole</em>, где определены <em>Qt::DisplayRole, Qt::UserRole</em>. Станет понятно для чего ещё можно реализовать такую модель. Например, поменять шрифт некоторых пунктов <em>(Qt::FontRole)</em>. Выровнять текст пункта меню, как то по особенному. Или задать текст всплывающей подсказки. Смотрите в упомянутый enum. Возможно вы найдёте там то что искали уже давно.</p>

<h2 id="sample">Исходный код примера</h2>
<p>Возможно вам будет интересно изучить этот код в работе. Для этих целей был создана <a target="_blank" href="https://github.com/stanislav888/AddressBook">реализация небольшой адресной книги.</a> 
</p>
<spoiler title="как скачать код с github.com">
	Начальная настройка проекта:
	<ol>
		<li>Скачайте проект <em>"git clone https://github.com/stanislav888/AddressBook.git"</em></li>
		<li>Меняете текущий каталог <em>"cd AddressBook"</em></li> 
		<li>Инициализируйте подмодуль <em>"git submodule init"</em></li>
		<li>Подгружаете код подмодуля в проект <em>"git submodule update"</em></li>
		<li>Открываете и собираете проект</li>
		<li>Запускаете программу</li>
		<li>Если всё хорошо, появиться окно выбора\создания файла базы данных. Можете посмотреть что за программа. Для заполнения тестовыми данными есть кнопочка "Fill test data"</li>
	</ol>

Для сборки надо иметь QtCreator c Qt не ниже 5.0. Лично я собирал проект с Qt 5.5.0 компилятором gcc 5.3.1. Хотя проект будет собираться и даже работать на Qt 4.8.1. Для отладки БД можно использовать расширение для Firefox <a href="https://addons.mozilla.org/en-US/firefox/addon/sqlite-manager/">SQLite Manager</a>.
</spoiler>

<h1>Способ №2. Быстрое создание модели из перечисления в SQL БД</h1>
<p>
Конечно же самый правильный способ организации перечислений. Это хранить их в базе, в виде отдельных таблиц. И подгружать в комбобоксы в конструкторах форм. И было бы идеально иметь какое-то универсальное решение. Вместо написания отдельных классов моделей, для каждого перечисления.
</p>
<p>Для реализации нам потребуется <em>QSqlQueryModel</em>. Это похожая модель. Она тоже наследник <em>QAbstractItemModel</em>, но используется для отображения результатов SQL запроса <em>QSqlQuery</em> в таблице <em>QTableView.</em> В данном случае, наша задача приспособить данный класс. Что бы он давал данные так же как в первом примере.</p>
Вы удивитесь, но код получился небольшим.
    
```cpp
// addressdialog.h
/// #pragma once
#include <QSqlQueryModel>

class BaseComboModel : public QSqlQueryModel
{
	Q_OBJECT

	QVariant dataFromParent(QModelIndex index, int column) const;

public:
	explicit BaseComboModel( const QString &columns, const QString &queryTail, QObject *parent = 0 );
	virtual QVariant data(const QModelIndex &item, int role = Qt::DisplayRole) const;
	virtual int rowCount(const QModelIndex &parent) const;
};

// basecombomodel.cpp
#include "basecombomodel.h"
#include <QSqlQuery>

namespace
{
	enum Columns // Depends with 'query.prepare( QString( "SELECT ... '
	{
		Id,
		Data,
	};
}

BaseComboModel::BaseComboModel( const QString& visualColumn, const QString& queryTail, QObject *parent ) :
	QSqlQueryModel( parent )
{
	QSqlQuery query;
	query.prepare( QString( "SELECT %1.id, %2 FROM %3" ).arg( queryTail.split( ' ' ).first() ).arg( visualColumn ).arg( queryTail ) );
	// I.e. query.prepare( "SELECT country.id, countryname || ' - ' || countrycode  FROM country" );
	query.exec();
	QSqlQueryModel::setQuery( query );
}

QVariant BaseComboModel::dataFromParent( QModelIndex index, int column ) const
{
	return QSqlQueryModel::data( QSqlQueryModel::index( index.row() - 1 // "- 1" because make first row empty
														, column ) );
}

int BaseComboModel::rowCount(const QModelIndex &parent) const
{
	return QSqlQueryModel::rowCount( parent ) + 1; // Add info about first empty row
}

QVariant BaseComboModel::data(const QModelIndex & item, int role /* = Qt::DisplayRole */) const
{
	QVariant result;

	if( item.row() == 0 ) // Make first row empty
	{
		switch( role )
		{
			case Qt::UserRole:
				result = 0;
				break;
			case Qt::DisplayRole:
				result = "(please select)";
				break;
			default:
				break;
		}
	}
	else
	{
		switch( role )
		{
			case Qt::UserRole:
				result = dataFromParent( item, Id );
				break;
			case Qt::DisplayRole:
				result = dataFromParent( item, Data );
				break;
			default:
				break;
		}
	}

	return result;
}

// Использование модели в форме(addressdialog.ui) выглядит примерно так
ui->countryCombo->setModel(  new BaseComboModel( "countryname || ' - ' || countrycode", "country",  this ) );

```
    
<img src="https://habrastorage.org/web/3ea/557/1ef/3ea5571efda740ed9769bf201b60b91a.png"/>
<p>В данной реализации, всю работу делает <em>QSqlQueryModel</em>. Надо только немного переопределить логику <em>QSqlQueryModel::data().</em> Для начала представьте, что в модель записывается SQL запрос <em>"SELECT country.id, countryname || ' - ' || countrycode  FROM country"</em>.</em> Конечно в коде проекта это немного более замысловато. Но если отладить там будет сформирована именно такая строка. Запрос выводит два столбца. Первичный ключ<em>("id").</em> И человекочитаемое значние, видимое на скриншоте. Поскольку все результаты SQL запроса оказываются в <em>Qt::DisplayRole</em> у <em>QSqlQueryModel</em>. То без изменения <em>QSqlQueryModel</em>, в качестве модели комбобокса, выдаст просто список "id". А человекочитаемое значение не будет видно. Т.к. комбобокс никак не использует второй столбец модели(запроса). Вы это увидите, если закомментируете объявление и реализацию <em>BaseComboModel::data().</em></p>
Для того что бы увидеть список стран, как на скриншоте, <em>BaseComboModel::data()</em>:
<ul>
	<li>возвращает данные первого запрошенного столбца<em>("id")</em> как <em>Qt::UserRole</em> первого столбца</li>
	<li>возвращает данные второго столбца<em>("countryname || ' - ' || countrycode")</em> как <em>Qt::DisplayRole</em> первого столбца</li>
	<li>добавляет строку "(please select)" в самом начале. За счёт смещения номеров при запросе данных от <em>QSqlQueryModel</em>. Т.е. к результатам SQL запроса, модель сама добавляет ещё одну строку</li>
</ul>
<p>
Таким образом вы можете быстро и легко делать модели для <em>QComboBox-а</em> с помощью <em>BaseComboModel.</em> Например, у вас есть SQL таблица месяцев в году("months"). Где два столбца, "id" и "monthname". Вам можно заполнить комбобокс выбора месяца следующим образом:
<strong>ui->monthsCombo->setModel( new BaseComboModel( "monthname", "months", this ) );</strong>
Получить значение "id" выбранного месяца <em>ui->monthsCombo->itemData( ui->monthsCombo->currentIndex(), Qt::UserRole );</em>. Получть значение видимое пользователю <em>ui->monthsCombo->currentText();</em>. Этот код гораздо компактнее всех остальных случаев. Большинство разработчиков в данной ситуации пишут, отдельно запрос к базе <em>(QSqlQuery)</em>. А потом, в цикле, добавляют полученные записи в комбобокс, через <em>QComboBox::addItem()</em>. Это конечно рабочее, но не самое красивое решение.
</p>

<h2>Практика</h2>
<p>Подозреваю, не все поняли как тут всё устроено и работает. Просто потому что для этого нужен очень специфический опыт реализации своих моделей. В этом случае, что бы ваше время на статью не пропало даром. Давайте просто попробуем использовать приведённый код на практике. Что бы потом, со временем понять его.</p>
Два варианта как это сделать:
<ol>
	<li>Эксперименты на основе моего приложения - адресной книги, упомянутой выше. Заголовок и реализация <em>BaseComboModel</em> уже присутствуют в проекте. Примеры ниже, будут на её основе</li>
	<li>Использовать любое другое приложение работающее с SQL БД. Это не обязательно должна быть SQLite. Подойдёт любая база! Вы можете просто вставить код из листинга выше, в файл реализации любой формы. 
Конечно, было бы правильно сделать отдельные файлы, заголовочный и реализацию для <em>BaseComboModel</em>. Будем считать что пока нам это делать лень. Вам конечно придётся немного побороться с ошибками компиляции. Но они будут  простыми. В таблицах, из которых вы будете брать данные для комбобокса. Обязан присутствовать столбец <em>"id"</em></li>
</ol>

Параметры конструктора <em>BaseComboModel( const QString &columns, const QString &queryTail, QObject *parent = 0 )</em>:
<ul>
	<li><strong>const QString &columns</strong>. Формирование человекочитаемого названия пункта для пользователя. В примере выше <em>"countryname || ' - ' || countrycode"</em> применяется конкатенация двух столбцов через дефис. Оператор конкатенации "||" специфичный для SQLite. Можно указать несколько столбцов через запятую. Но показываться будет только первый</li>
	<li><strong>const QString &queryTail</strong>. "Хвост" запроса. Содержимое SQL запроса после <em>"FROM"</em>. Очевидно, в этой строке, сначала должно быть имя таблицы из которой будут браться данные. Но потом можно добавить условие <em>"WHERE"</em> и ещё много всего</li>
</ul>
<p>
	Далее, надо добавить на форму <em>QComboBox</em> с которым вы будете экспериментировать. В моём случае это будет <em>addressbookmainwindow.ui</em>. Имя нового виджета <em>ui->comboBox</em></p>
<img src="https://habrastorage.org/web/076/fed/c53/076fedc53471453cb1af859a491062fc.png"/><br/><br/>
	Теперь будем заполнять этот комбобокс разными способами	<table cellpadding="5">
		<tr valign="top"><td align="right"> <img src="https://habrastorage.org/web/4cf/199/782/4cf19978227a430bb402d53dac9616b6.png"/> </td><td><strong>ui->comboBox->setModel( new BaseComboModel( "countryname", "country", this ) );</strong> <br/><em>"SELECT country.id, countryname FROM country"</em>. <br/>Просто список стран</td></tr>
		<tr valign="top"><td  align="right"><img src="https://habrastorage.org/web/b38/f8f/8cf/b38f8f8cfd9649129b1f3b98f487a12a.png"/></td><td><strong>ui->comboBox->setModel( new BaseComboModel( "countryname", "country WHERE countrycode IN ( 'US', 'RU', 'CN' )", this ) );</strong> <br/><em>"SELECT country.id, countryname FROM country WHERE countrycode IN ( "US", "RU", "CN" )"</em>. <br/>Некоторые страны выбранные по коду.
		</td>
		</tr>
		<tr valign="top"><td  align="right"><img src="https://habrastorage.org/web/e20/146/e42/e20146e426f34344b7e54425efd0af08.png"/></td><td><strong>ui->comboBox->setModel( new BaseComboModel( "lastname", "persons", this ) );</strong> <br/><em>"SELECT persons.id,, lastname FROM persons"</em>. <br/>Список фамилий записанных в базе. Что бы они были, надо кликнуть кнопку "Fill test data"</td></tr>
		<tr valign="top"><td align="right"><img src="https://habrastorage.org/web/62e/1f3/dc8/62e1f3dc83c146af8768ad8ce31d6bfb.png"/></td><td><strong>ui->comboBox->setModel( new BaseComboModel( "lastname || ' - ' || email", "persons LEFT JOIN address AS a ON a.id = persons.addressid", this ) );</strong> <br/><em>"SELECT persons.id, lastname || ' - ' || email FROM persons LEFT JOIN address AS a ON a.id = persons.addressid"</em>. <br/>Список фамилий с email aдресами. Не забывайте что <em>"||"</em> оператор конкатенации строк только в SQLite. Для других баз понадобится переделать конкатенацию</td></tr>
		<tr valign="top" align="right"><td><img src="https://habrastorage.org/web/190/33f/686/19033f6865b74638ab37ef6be5e16ff4.png"/></td><td><strong>ui->comboBox->setModel( new BaseComboModel( "lastname || ' - ' || countryname", "persons INNER JOIN address AS a ON a.id = persons.addressid INNER JOIN country AS c ON a.countryid = c.id", this ) );</strong> <br/><em>"SELECT persons.id, lastname || ' - ' || countryname FROM persons INNER JOIN address AS a ON a.id = persons.addressid INNER JOIN country AS c ON a.countryid = c.id"</em>. <br/>Список фамилий с соответствующими странами</td></tr>
	</table>
Конечно, все эти фокусы с <em>"JOIN"</em> и <em>"WHERE"</em> выглядят интересно. Но в большинстве случаев не нужны. Поэтому и было решено использовать два параметра в конструкторе. Вместо того чтобы подавать туда SQL запрос целиком. Если вы храните все перечисления в одной таблице. И разделяете эти перечисления по какому-то дополнительному ключу. Лучше сделать третий параметр, со значением этого ключа. Вместо того чтобы использовать каждый раз <em>"WHERE"</em>.
Повторюсь, как получить <em>"id"</em> выбранной записи <br/><em>ui->comboBox->itemData( ui->comboBox->currentIndex(), Qt::UserRole );</em></p>

<h1>Заключение</h1>
<p>Надеюсь, несмотря на сложность кода. Вы извлекли что то полезное для себя. Если хотите узнать больше о приложении "AddressBook" приведённом здесь ради примера. Смотрите статью <a href="https://habrahabr.ru/post/328670/">"Автоматизация обмена данными Qt форм с SQL базой данных".</a></p>
