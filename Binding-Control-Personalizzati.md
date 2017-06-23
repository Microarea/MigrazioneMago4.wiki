In questa pagina vedremo un esempio di utilizzo di un control personalizzato.

I passaggi da eseguire sono molto semplici:
* Registrare opportunamente il Control nell’interface del progetto;
* Creare la Tile nella quale verrà inserito il control stesso;

# Prima di iniziare
Un prerequisito importante è l’utilizzo della DECLARE_DYNCREATE per la classe che definisce il control da creare dinamicamente in fase di esecuzione.

Questa è l’oggetto che useremo come esempio:

```
//=============================================================================
//                  Class CGanttCtrl
//=============================================================================
class TB_EXPORT CGanttCtrl : public CManagedParsedCtrl, public CGanttWrapper
{
       DECLARE_DYNCREATE (CGanttCtrl)
 public:
       CGanttCtrl ();
public:
       virtual BOOL OnCreateManaged     (DWORD dwStyle, const RECT& rect, 
                                         CWnd* pParentWnd, UINT nID);
       virtual BOOL OnEnableCtrlManaged (BOOL bEnable = TRUE);
       virtual HWND GetManagedHandle    ();
       virtual void OnAfterAttachControl();
protected:      
       //{{AFX_MSG(CParsedBitmap)
       afx_msg LRESULT OnGetControlDescription(WPARAM wParam, LPARAM lParam);
 
       DECLARE_MESSAGE_MAP ();
};
```

# Binding

Il primo passo sarà la registrazione del control dell’interface : 

```
BEGIN_REGISTER_CONTROLS()
BEGIN_CONTROLS_TYPE(DataType::Void)
	REGISTER_EDIT_CONTROL(MOGanttCtrl, _T("MO Gantt Control"), CGanttCtrl, FALSE)
END_CONTROLS_TYPE()
END_REGISTER_CONTROLS()

```

Il secondo passo  e' creare una Tile nella quale inserire il control:
```
{
  "id": "IDD_GANTT_GANTT",
  "type": "Tile",
  "exStyle": 262144,
  "x": 0,
  "y": 0,
  "width": 451,
  "height": 99,
  "name": "MOGantt",
  "text": "Work Gantt",
  "size": "AutoFill",
  "tileStyle": "Normal",
  "collapsible": true,
  "collapsed": true,
  "items": [
    {
      "id": "IDC_GANTT_GANTT",
      "type": "Button",
      "controlClass": "MOGanttCtrl",
      "x": 1,
      "y": 1,
      "width": 450,
      "height": 97,
      "ownerDraw": true
    }
  ]
}
```

# Azioni sul Documento


Ultimo passaggio re-implementare nel documento il metodo OnParsedControlCreated : 


```

void BDGantt::OnParsedControlCreated(CParsedCtrl* pCtrl)
{
	UINT nIDC = (UINT)pCtrl->GetCtrlID();

	if (nIDC == IDC_GANTT_GANTT)
	{
		m_pNewGantt = dynamic_cast<CGanttCtrl*>(pCtrl);
		ASSERT_VALID(m_pNewGantt);
		m_pNewGantt->AttachDocument(this);
	}
}

```
Ecco infine come apparira' la Tile:


[[screenshots/ExternalControl.png]]


