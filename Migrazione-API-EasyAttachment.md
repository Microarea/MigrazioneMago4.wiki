E’ stato eliminata la classe statica DMSLinker. Al suo posto sono state create due interfacce:
IDMSReporitoryManager e CDMSAttachmentManagerObj.
## IDMSReporitoryManager 
E’ l’interfaccia programmativa che permette di interagire con repository del DMS per operazioni di archiviazione e di ricerca
Per utilizzarla è necessario include il file < TbOleDb\TbExtensionsInterface.h>

```class TB_EXPORT IDMSRepositoryManager : public CObject
{
public:
	virtual ~IDMSRepositoryManager() {};

public:
	virtual CAttachmentInfo*    GetAttachmentInfo(int attachmentID) { return NULL; }
	virtual CAttachmentsArray*  GetAttachments(CString docNamespace, CString docKey, AttachmentFilterTypeEnum filterType) { return NULL; }
	virtual	void		OpenAttachment(int attachmentID) { return; }
	virtual int		GetAttachmentsCount(CString docNamespace, CString docKey, AttachmentFilterTypeEnum filterType) { return -1; }
	virtual CString		GetAttachmentTempFile(int attachmentID) { return _T(""); }
	virtual bool		GetAttachmentBinaryContent	(int attachmentID, DataBlob& binaryContent, DataStr& fileName, DataBool& veryLargeFile) { return FALSE; }
	virtual bool		DeleteAttachment	        (int attachmentID) { return FALSE; }
	virtual bool		DeleteDocumentAttachments       (const CString& docNamespace, const CString& docKey, CString& result) { return FALSE; }
	virtual bool		DeleteAllERPDocumentInfo	(const CString& docNamespace, const CString& docKey, CString& result) { return FALSE; }

	//CheckOut/CheckOut operations
	virtual bool		CheckIn				(int attachmentID) { return FALSE; }
	virtual bool		CheckOut			(int attachmentID) { return FALSE; }
	virtual bool		Undo				(int attachmentID) { return FALSE; }

	virtual bool		SosConnectorEnabled		() { return FALSE; }
//used from WOORM
	virtual CTypedBarcode	GetBarcodeValue	   (CString reportNamespace, CBaseDocument* pCallerDoc, CString reportName, bool bArchivePdf) { CTypedBarcode aTypedBarcode; return aTypedBarcode; }
	virtual CString		GetPdfFileName     (CString reportNamespace, CBaseDocument* pCallerDoc, CString alternativeName) { return _T(""); }
	virtual ::ArchiveResult	ArchiveReport	(CString pdfFileName, CString reportTitle, CBaseDocument* pCallerDoc, CString barcode, bool deletePdfFileName, CString& result) { return ArchiveResult::Cancel; }
	virtual ::ArchiveResult	AttachArchivedDocInDocument(int archivedDocID, CString documentNamespace, CString primaryKey, int& attachmentID, CString& result) { return ArchiveResult::Cancel; }
	virtual ::ArchiveResult	GeneratePapery	(const CString& reportName, const CString& strBarcode, CBaseDocument* pCallerDoc, CString& strMessage) { return ArchiveResult::Cancel; }
};
```
E’ possibile utilizzare il DMSRepositoryManager mediante l’API:
TB_EXPORT IDMSRepositoryManager* AFXAPI AfxGetIDMSRepositoryManager(); che restituisce l'istanza della classe DMSRepositoryManager che implementa i metodi dell'interfaccia.

Esiste un IDMSRepositoryManager per contesto di company.

Porting delle funzioni statiche del DMSLinker nella  nuova interfaccia IDMSRepositoryManager:

DMSLinker:: |AfxGetIDMSRepositoryManager()->
-------------------------|-------------------------
s_pfGetAttachmentInfo | GetAttachmentInfo
s_pfGetAttachments | GetAttachments
s_pfOpenAttachment | OpenAttachment
s_pfGetAttachmentsCount | GetAttachmentsCount
s_pfGetAttachmentTempFile | GetAttachmentTempFile
s_pfGetBarcodeValue | GetBarcodeValue
s_pfGetPdfFileName | GetPdfFileName
s_pfAttachArchivedDocInDocument | AttachArchivedDocInDocument
s_pfGetAttachmentBinaryContent | GetAttachmentBinaryContent
s_pfSosConnectorEnabled | SosConnectorEnabled


## CDMSAttachmentManagerObj
E’ l’interfaccia programmativa propria di CAbstractFormDoc che permette di interagire con gli allegati di un documento in modo semplice e diretto a partire dall’istanza del documento.

```class TB_EXPORT CDMSAttachmentManagerObj : public CObject
{
	DECLARE_DYNAMIC(CDMSAttachmentManagerObj)

public:
	CAbstractFormDoc* m_pDocument;


public:
	void AttachDocument(CAbstractFormDoc* pDocument) { m_pDocument  = pDocument;}

	virtual ::ArchiveResult		AttachReport	(const CString& pdfFileName, const CString& reportTitle, const CString& barcode, int& nAttachmentId, CString& strMessage) = 0;
	virtual ::ArchiveResult		AttachFile	(const CString& fileName, const CString& description, int& attachmentID, CString& strMessage) = 0;
	virtual ::ArchiveResult		AttachBinaryContent(const DataBlob& binaryContent, const CString& fileName, const CString& description, int& attachmentID, CString& strMessage) = 0;
	virtual ::ArchiveResult		AttachArchivedDocument(int archivedDocID, int& attachmentID, CString& strMessage) = 0;
	virtual	::ArchiveResult		AttachFromTable	(CString& strMessage) = 0;
	virtual ::ArchiveResult		AttachPapery	(const CString& reportName, const CString& description, const CString& strBarcode, CString& strMessage) = 0;

	virtual CAttachmentInfo*	GetAttachmentInfo(int attachmentID) = 0;
	virtual CAttachmentsArray*      GetAttachments	(AttachmentFilterTypeEnum filterType) { return NULL; }
	virtual void			OpenAttachmentsListForm	(CUIntArray* pSelectedAttachmentID) = 0;
};
```
Un’istanza di CDMSAttachmentManagerObj è presente nella classe CAbstractFormDoc:
```protected:	
	CWoormInfo*	m_pWoormInfo;
	//DMS 
	CDMSAttachmentManagerObj*	m_pDMSAttachmentManager;
……..
```
Si riesce ad utilizzarlo mediante il metodo:

```CDMSAttachmentManagerObj* CDMSAttachmentManagerObj () const {return m_pDMSAttachmentManager;}```

Porting delle funzioni statiche del DMSLinker nella  nuova interfaccia CDMSAttachmentManagerObj:

DMSLinker:: |CDMSAttachmentManagerObj()->
-------------------------|-------------------------
s_pfAttachFile | AttachFile
s_pfAttachArchivedDoc | AttachArchivedDocument
s_pfAttachBinaryContent | AttachBinaryContent
s_pfGetAttachmentInfo | GetAttachmentInfo
s_pfGetAttachments | GetAttachments
