+ [TreeBankDrawable](#treebankdrawable)
+ [ParseTreeDrawable](#parsetreedrawable)
+ [LayerInfo](#layerinfo)
+ [Automatic Annotation](#automatic-annotation)

## TreeBankDrawable

İşaretlenmiş TreeBank'ı yüklemek için

	TreeBankDrawable(string folder, string pattern)
	a = new TreeBankDrawable("/Turkish-Phrase", ".train")

	TreeBankDrawable(string folder)
	a = new TreeBankDrawable("/Turkish-Phrase")

	TreeBankDrawable(string folder, string pattern, int from, int to)
	a = new TreeBankDrawable("/Turkish-Phrase", ".train", 1, 500)

Bir TreeBankDrawable'daki tüm ağaçlara erişmek için

	for (int i = 0; i < a.SentenceCount(); i++){
		ParseTreeDrawable parseTree = (ParseTreeDrawable) a.Get(i);
		....
	}

## ParseTreeDrawable

Kaydedilmiş bir ParseTreeDrawable'yi yüklemek için

	ParseTreeDrawable(FileInputStream file)
	
kullanılır. Genel olarak tek tek ParseTree yüklemek yerine yukarıda anlatıldığı gibi bir TreeBankDrawable yüklemek daha mantıklıdır.

Bir ParseTreeDrawable'nin düğüm sayısını

	int NodeCount()
	
yaprak sayısını 

	int LeafCount()
	
içinde yer alan kelime sayısını da

	int WordCount(boolean excludeStopWords)
	
metodları ile bulabiliriz.

## LayerInfo

İşaretlenmiş bir kelimenin bilgileri LayerInfo sınıfında tutulur. İşaretlenmiş kelimenin morfolojik
analizi

	MorphologicalParse GetMorphologicalParseAt(int index)

İşaretlenmiş kelimenin anlamı

	String GetSemanticAt(int index)

İşaretlenmiş kelimenin özne, dolaylı tümleç, vs. shallow parse tagı

	String GetShallowParseAt(int index)

İşaretlenmiş kelimenin argüman tagı

	Argument GetArgumentAt(int index)
	
Bir düğümdeki kelime sayısı

	int GetNumberOfWords()

## Automatic Annotation

Bir cümlenin argümanlarını otomatik olarak belirlemek için

	TurkishAutoArgument()

sınıfı kullanılır. 

	void AutoArgument(ParseTreeDrawable parseTree, Frameset frameset);

ile ağacın argümanları otomatik olarak işaretlenir.

Bir cümlede otomatik olarak morfolojik belirsizlik gidermek için

	TurkishTreeAutoDisambiguator(RootWordStatistics rootWordStatistics)
								  
sınıfı kullanılır. Örneğin,

	a = TurkishTreeAutoDisambiguator(new RootWordStatistics());
	a.AutoDisambiguate(parseTree);

ile ağacın morfolojik belirsizlik gidermesi otomatik olarak yapılır.

Bir cümlede adlandırılmış varlık tanıma yapmak için

	TurkishSentenceAutoNER()

sınıfı kullanılır. Örneğin,

	a = TurkishTreeAutoNER();
	a.AutoNER(parseTree);

ile ağacın varlık tanıma otomatik olarak yapılır.

Bir cümlede anlamsal işaretleme için

	TurkishTreeAutoSemantic()

sınıfı kullanılır. Örneğin,

	a = TurkishTreeAutoSemantic();
	a.AutoSemantic(parseTree);

ile ağacın anlamsal işaretleme otomatik olarak yapılır.
