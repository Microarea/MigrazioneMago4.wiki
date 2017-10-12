E’ stato eliminata la classe statica DMSLinker. Al suo posto sono state create due interfacce:
IDMSReporitoryManager e CDMSAttachmentManagerObj.

##IDMSReporitoryManager## 
E’ l’interfaccia programmativa che permette di interagire con repository del DMS per operazioni di archiviazione e di ricerca
Per utilizzarla è necessario include il file < TbOleDb\TbExtensionsInterface.h>

```/=========================================================================================
//	class IDMSRepositoryManager
//		Interfaccia per esporre i metodi esternamente a Extension del DMSRepositoryManager del DMS
//=========================================================================================
class TB_EXPORT IDMSRepositoryManager : public CObject
{
public:
	virtual ~IDMSRepositoryManager() {};

public:
	virtual CAttachmentInfo*	GetAttachmentInfo(int attachmentID) { return NULL; }
	virtual CAttachmentsArray*  GetAttachments(CString docNamespace, CString docKey, AttachmentFilterTypeEnum filterType) { return NULL; }
	virtual	void		OpenAttachment(int attachmentID) { return; }
	virtual int			GetAttachmentsCount(CString docNamespace, CString docKey, AttachmentFilterTypeEnum filterType) { return -1; }
	virtual CString		GetAttachmentTempFile(int attachmentID) { return _T(""); }
	virtual bool				GetAttachmentBinaryContent	(int attachmentID, DataBlob& binaryContent, DataStr& fileName, DataBool& veryLargeFile) { return FALSE; }
	virtual bool				DeleteAttachment	(int attachmentID) { return FALSE; }
	virtual bool				DeleteDocumentAttachments	(const CString& docNamespace, const CString& docKey, CString& result) { return FALSE; }
	virtual bool				DeleteAllERPDocumentInfo	(const CString& docNamespace, const CString& docKey, CString& result) { return FALSE; }

	//CheckOut/CheckOut operations
	virtual bool				CheckIn						(int attachmentID) { return FALSE; }
	virtual bool				CheckOut					(int attachmentID) { return FALSE; }
	virtual bool				Undo						(int attachmentID) { return FALSE; }

	virtual bool				SosConnectorEnabled			() { return FALSE; }

```