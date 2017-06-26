# Prima di iniziare

In questa pagina vi forniremo le istruzioni da seguire per migrare l'inserimento di una tab dialog nel tabber di un documento di Mago.


# Come personalizzare un tabber in json

Il tabber in Mago.net corrispondeva ad un oggetto descritto in C++ del tipo CTabManager. 
Invece ora il tabber è un oggetto descritto in json che contiene al suo interno uno o più Tile Group o Tab Dialog.

Partiamo dall'esempio base: abbiamo un client document che aggiunge una tab dialog all'anagrafica degli Articoli di Mago.

'''C++
//-----------------------------------------------------------------------------
void CDCollectionItems::Customize()
{
	AddTabDialog
		(
			IDD_COLLECTION_ITEMS_TAB_DLG, 
			RUNTIME_CLASS(CCollectionItemsTabDlg)//, 
			//_NS_TABMNG("ItemsTileManager") 
		);
}
'''

