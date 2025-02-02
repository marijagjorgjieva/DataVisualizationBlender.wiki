Фајлот helpers.py претставува збир на помошни функции наменети за кои се користат во програмата и се повикуваат од операторите, или пак од други helpers методи. 

# Функции за работа со облаци од зборови
`process_text_tfidf(text)`
Пресметува TF-IDF резултати за зборовите во даден текст.

`generate_word_cloud_tfidf(filepath, low_color, high_color, word_limit)`
Генерира облак од зборови во Blender користејќи TF-IDF анализа.

`process_text_lda(text, custom_stopwords)`
Претпроцесира текст со отстранување на интерпункција и stopwords.

`generate_topic_model(filepath, n_topics, word_limit)`
Генерира облак од зборови според теми користејќи Latent Dirichlet Allocation (LDA).

`create_word_text_object_topic(word, topic, location, color)`
Создава 3D текстуален објект во Blender за даден збор, му доделува боја според неговата тема и го додава во колекцијата „Word Clouds“.

`delete_word_cloud()`
Го брише целиот облак од зборови во сцената со отстранување на сите објекти во соодветната колекција.

`load_text_file(filepath)`
Ја вчитува содржината на текстуална датотека и ја враќа како стринг.

`process_text_freq(text)`
Ги брои појавувањата на зборови во даден текст, игнорирајќи интерпункција и чести зборови (stopwords).

`get_word_clouds_collection()`
Ја враќа постоечката или креира нова Blender колекција наречена „Word Clouds“.

`create_word_text_object(word, frequency, min_frequency, max_frequency, location, low_color, high_color)`
Создава текстуален објект со големина што зависи од зачестеноста на зборот и му доделува боја интерполирана помеѓу low_color и high_color.

`generate_word_cloud(filepath, low_color, high_color, word_limit)`
Генерира облак од зборови врз основа на зачестеноста на зборовите во текстуална датотека.

# Функции за работа со оски
`delete_axis(axis)`
Ги брише сите објекти во сцената кои припаѓаат на дадена оска.

`create_axis(context, axis, color)`
Создава 3D оска во Blender со ознаки и бројчани вредности, во дадена боја.

`get_max_value_from_csv(filepath)`
Ја анализира CSV-датотеката и ја враќа најголемата апсолутна вредност меѓу координатите X, Y и Z.

# Функции за креирање графикони
`delete_scatter_plot_objects()`
Ги брише сите објекти од колекцијата „ScatterPlot“.

`delete_line_plot_objects()`
Ги брише сите објекти од колекцијата „LineChart“.

`create_line_chart(context)`
Генерира линиски графикон од CSV-датотека во Blender.

`delete_bar_chart_objects()`
Ги брише сите објекти од колекцијата „BarChart“.

`create_bar_chart(context)`
Генерира 3D столбест графикон врз основа на CSV-датотека.

`delete_histogram_objects()`
Ги брише сите објекти од колекцијата „Histogram“.

`create_histogram(context)`
Создава 3D хистограм базиран на нумерички вредности од CSV-датотека.

`compute_histogram(values, num_bins)`
Го пресметува хистограмот, враќајќи ги границите на биновите и зачестеностите.

# Функции за работа со материјали и бои
`create_material_from_color(color)`
Создава Blender материјал со дадена боја.

`create_material_from_color_with_alpha(color)`
Создава Blender материјал со поддршка за транспарентност (алфа канал).

`vary_color(color, variation)`
Генерира варијанта на дадена боја со случајна мала промена.