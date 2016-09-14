using NTTDATA.FinaPrexiOCR.Common;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Collections.Specialized;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Management;
using System.Net;
using System.Text;
using System.Windows.Forms;
using System.Xml;
using Tesseract;

namespace imgDispAndRecog
{
    /// <summary>
    /// BatchOCR
    /// </summary>
    public partial class BatchOCR : Form
    {

        /// <summary>
        /// EXlog4net object
        /// </summary>
        private static EXlog4net m_objLogger;

        // The default folder path
        private string strHomeDirPath = Common.strHomeDirPath;

        // The default form definition path
        private string strDefPath = Common.strDefPath;

        private DirectoryInfo di;

        private string nodePathClient = string.Empty;
        private string nodeNameClient = string.Empty;
        private string nodePathiAD = string.Empty;
        
        // tesseract-OCR object
        static private String strTessLang = "eng";
        protected TesseractEngine engineE = new TesseractEngine(@".\Tesseract-OCR\tessdata",
                strTessLang, EngineMode.Default, String.Empty);
        
        static private PageIteratorLevel level = PageIteratorLevel.TextLine;

        private Page page = null;
        private ResultIterator ri = null;

        // list for form difinition information.
        private List<DefiniitonElement> defElmList = new List<DefiniitonElement>();

        // list for output to DataGridView
        private List<DataGridViewObj> ocrResultObj = new List<DataGridViewObj>();

        // keyword list (It has a file name additional flags.)
        private List<String> appendItemKey = new List<string>();

        // list for double check (a file name additional flags)
        private List<int> appendCount = new List<int>();

        private BackgroundWorker bw;

        // OCR directory path
        private String ocrFolderPath = string.Empty;
        
        private String currentDirPath = System.IO.Directory.GetCurrentDirectory();

        // directory For cut-out image.
        private String saveFolderPath = string.Empty;

        // return value judgement
        private int ret = 0;

        /// <summary>
        /// deleted line's attribute data(empty data)
        /// </summary>
        private DataTable dtDeletedData = null;

        /// <summary>
        /// BatchOCR constructor
        /// </summary>
        public BatchOCR()
        {
            InitializeComponent();

            m_objLogger = EXlog4net.GetLogger(typeof(BatchOCR).FullName);
        }

        /// <summary>
        /// Disable Close Button and Alt-F4 from Title bar of a Window.
        /// </summary>
        protected override CreateParams CreateParams
        {
            get
            {
                CreateParams cp = base.CreateParams;
                cp.ClassStyle = cp.ClassStyle | 0x200;
                return cp;
            }
        }

        #region Event

        /// <summary>
        /// Load the OCR definition file and initializes the form.
        /// </summary>
        private void BatchOCR_Load(object sender, EventArgs e)
        {
            // If the window is larger than the display size, reduce the display width.
            SetWindowSize();

            // load the ocr difinition file.
            GetOCRDefinitions();
            InitTabControl();
            // Expansion of the tree view
            treeView_TreeForBatch.BeforeExpand += new TreeViewCancelEventHandler(treeView_TreeForBatch_BeforeExpand);

            treeView_TreeForBatch.Sorted = true;

            treeView_TreeForBatch_InitTree();

            // Gets the list of documents that have been registered.
            Common.GetDocuments(treeview_TreeForiAD);

            treeview_TreeForiAD.Nodes[0].EnsureVisible();

            listView_FolderPath.View = View.Details;

            //textBox_FolderPath.Text = System.IO.Path.GetFullPath(@strHomeDirPath);

            //ret = Common.CheckDirectoryExistence(textBox_FolderPath.Text);

            //if (ret != 0)
            //{
            //    textBox_FolderPath.Text = @"C:\";
            //}

            getFileItemInDir(textBox_FolderPath.Text);

            //InitTabControl();

            InitDataGridView();

            Common.OCRType = "batch";

            // initializes the dtDeletedData.
            dtDeletedData = new DataTable();
            dtDeletedData.Columns.Add("attibuteID", typeof(String));
            dtDeletedData.Columns.Add("attibuteData", typeof(String));

            this.Activate();
        }

        /// <summary>
        /// Get the subdirectories item list from the full path of the node to expand.
        /// </summary>
        void treeView_TreeForBatch_BeforeExpand(object sender, TreeViewCancelEventArgs e)
        {
            TreeNode tn = e.Node, tn2;
            string d = tn.FullPath;
            tn.Nodes.Clear();
            di = new DirectoryInfo(d);
            try
            {
                foreach (DirectoryInfo d2 in di.GetDirectories())
                {
                    tn2 = new TreeNode(d2.Name, 1, 2);
                    tn.Nodes.Add(tn2);
                    tn2.Nodes.Add("...");
                }
            }
            catch { }

        }

        /// <summary>
        /// Occurs when the mouse pointer is over treeview and a mouse button is pressed.
        /// </summary>
        private void treeView_TreeForBatch_MouseDown(object sender, MouseEventArgs e)
        {
            // Get node selected position from the mouse coordinates
            treeView_TreeForBatch.SelectedNode = treeView_TreeForBatch.GetNodeAt(e.X, e.Y);　

            if (treeView_TreeForBatch.SelectedNode != null)
            {
                nodePathClient = treeView_TreeForBatch.SelectedNode.FullPath;
                nodeNameClient = treeView_TreeForBatch.SelectedNode.Text;

                // Keep folder path that you selected before one.
                string tmpPath = textBox_FolderPath.Text;
                textBox_Message.Clear();

                try
                {
                    getFileItemInDir(nodePathClient);
                }
                catch (Exception)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG115;
                    // Redisplay
                    getFileItemInDir(tmpPath);
                }
            }
        }

        
        /// <summary>
        /// Occurs before the tree node is selected.
        /// Cancels the selection if the non-folder and non-drawer is selected.
        /// </summary>
        private void treeview_TreeForiAD_BeforeSelect(object sender, TreeViewCancelEventArgs e)
        {
            // clear message.
            textBox_Message.Clear();

            // not a new folder
            if (e.Node.Tag != null)
            {
                NodeInfo objNodeInfo = (NodeInfo)e.Node.Tag;

                if (objNodeInfo.Type != "Drawer" && objNodeInfo.Type != "Folder" && objNodeInfo.Type != "NewFolder")
                {
                    // cancels the selection
                    e.Cancel = true;
                    treeview_TreeForiAD.SelectedNode = null;
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG109;
                }
            }
        }

        /// <summary>
        /// Occurs after the tree node is selected.
        /// </summary>
        /// <param name="sender">The object that raised the event.</param>
        /// <param name="e">An TreeViewEventArgs that contains the event data.</param>
        private void treeview_TreeForiAD_AfterSelect(object sender, TreeViewEventArgs e)
        {
            NodeInfo ni = (NodeInfo)e.Node.Tag;
            if (ni != null && ni.Type == "NewFolder")
            {
                treeview_TreeForiAD.LabelEdit = true;
                treeview_TreeForiAD.SelectedNode.BeginEdit();   
            }
        }

        /// <summary>
        /// Occurs when the mouse pointer is over treeview and a mouse button is pressed.
        /// Sets the folder name editing propriety.
        /// </summary>
        private void treeview_TreeForiAD_MouseDown(object sender, MouseEventArgs e)
        {
            treeview_TreeForiAD.LabelEdit = false;

            if (treeview_TreeForiAD.SelectedNode != null)
            {
                NodeInfo ni = (NodeInfo)treeview_TreeForiAD.SelectedNode.Tag;
                if (ni != null && ni.Type == "NewFolder")
                {
                    treeview_TreeForiAD.LabelEdit = true;
                    treeview_TreeForiAD.SelectedNode.BeginEdit();
                }
            }
        }

        /// <summary>
        /// Occurs after the tree node label text is edited.
        /// Input check of the file name.
        /// </summary>
        private void treeview_TreeForiAD_AfterLabelEdit(object sender, NodeLabelEditEventArgs e)
        {
            if (e.Label == null)
            {
                // Consideration of the case that had been registered with the name "New Folder"
                if (Common.IsDuplicateFolderName(e.Node.Parent.Nodes, e.Node.Text))
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG123;
                }

                return;
            }

            if (e.Label.Length == 0)
            {
                e.CancelEdit = true;
                return;
            }

            // Check unavailable characters
            ret = Common.CheckInvalidChars(e.Label);
            if (ret != -1)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG103;
                e.CancelEdit = true;
                return;
            }

            // Check duplicate folder name exists
            if (Common.IsDuplicateFolderName(e.Node.Parent.Nodes, e.Label))
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG123;
                e.CancelEdit = true;
            }
            else
            {
                textBox_Message.Clear();
            }

            e.Node.EndEdit(false);             
        }

        /// <summary>
        /// Provides data for the CellFormatting event of a DataGridView.
        /// When the OCR results are displayed in the view,
        /// change the background color of the cell with a specific value.
        /// If the equivalence of two or more lines followed in TemplateTitle column,
        /// Remove Borders and the value of the second and subsequent rows.
        /// (It looks like has been the previous row and merge.)
        /// </summary>
        private void dataGridView_OCRResult_CellFormatting(object sender, DataGridViewCellFormattingEventArgs e)
        {
            DataGridView dgv = (DataGridView)sender;

            // Check the column of the cell
            if (dgv.Columns[e.ColumnIndex].Name == "Result")
            {
                string val = (string)e.Value;

                // The value of the cell, changes the background color
                if (val == "OK")
                {
                    e.CellStyle.BackColor = Color.LightGreen;
                }
                else if (val == "NG")
                {
                    e.CellStyle.BackColor = Color.OrangeRed;
                    e.CellStyle.ForeColor = Color.White;
                }
                else if (val == "UNMATCH")
                {
                    e.CellStyle.BackColor = Color.Gray;
                }
            }

            // Cell binding
            // if first row, do nothing.
            if (e.RowIndex == 0)
                return;

            if ((dgv.Columns[e.ColumnIndex].Name == "TemplateTitle") && IsTheSameCellValue(e.ColumnIndex, e.RowIndex))
            {
                e.Value = "";
                e.FormattingApplied = true;
            }
        }       

        /// <summary>
        /// Occurs when a cell needs to be drawn.
        /// Merge Cells.
        /// </summary>
        private void dataGridView_OCRResult_CellPainting(object sender, DataGridViewCellPaintingEventArgs e)
        {
            DataGridView dgv = (DataGridView)sender;

            e.AdvancedBorderStyle.Bottom = DataGridViewAdvancedCellBorderStyle.None;

            if (e.RowIndex < 1 || e.ColumnIndex < 0)
                return;

            if ((dgv.Columns[e.ColumnIndex].Name == "TemplateTitle") && IsTheSameCellValue(e.ColumnIndex, e.RowIndex))
            {
                e.AdvancedBorderStyle.Top = DataGridViewAdvancedCellBorderStyle.None;
            }
            else
            {
                e.AdvancedBorderStyle.Top = dgv.AdvancedCellBorderStyle.Top;
            }

        }

        /// <summary>
        /// Occurs when the content within a cell is clicked.
        /// Only performing a subsequent process when the Delete button or Re-OCR button is pressed.
        /// </summary>
        private void dataGridView_OCRResult_CellContentClick(object sender, DataGridViewCellEventArgs e)
        {
            DataGridView dgv = (DataGridView)sender;

            if (dgv.Columns[e.ColumnIndex].Name == "DeleteButton")
            {
                DeleteButton_Click(dgv, e);

            }
            else if (dgv.Columns[e.ColumnIndex].Name == "IndividualOCRRun")
            {
                ReOCRButton_Click(dgv, e);
            }
        }

        /// <summary>
        /// Occurs when the SCAN button is clicked.
        /// Do continuous scanning.
        /// Saves the scanned image to a selected folder.
        /// </summary>
        private void ScanButton_Click(object sender, EventArgs e)
        {
            List<string> retPathList = Common.ExecuteScan(sender, e, 2);

            // If an error occurs during Scan
            if (retPathList.Count == 0)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG201;
                return;
            }

            string selectPath = textBox_FolderPath.Text + @"\";

            ret = Common.CheckDirectoryExistence(selectPath);
            if ( ret != 0)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG116;
                return;                
            }

            // Until the save process is finished, changing the folder is not allowed
            treeView_TreeForBatch.Enabled = false;

            try
            {
                for (int i = 0; i < retPathList.Count; i++)
                {
                    string savePath = selectPath;

                    savePath += Path.GetFileName(retPathList[i]);

                    File.Copy(retPathList[i], savePath);
                }
            }
            catch (Exception)
            {

                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG201;
                treeView_TreeForBatch.Enabled = true;
                return;                
            }

            getFileItemInDir(selectPath);
            treeView_TreeForBatch.Enabled = true;

            textBox_Message.ForeColor = Color.Black;
            
            textBox_Message.Text = Properties.Resources.MSG001;
        }

        /// <summary>
        /// Occurs when the OCR button is clicked.
        /// To image files under the selected folder, it carried a scan.
        /// It runs the OCR process based on the definition in the asynchronous.
        /// Until the OCR process is completed, control of each button and the data grid view is impossible.
        /// </summary>
        private void OCRButton_Click(object sender, EventArgs e)
        {

            bw = new BackgroundWorker();

            // If during the asynchronous processing.
            if (bw.IsBusy)
            {
                return;
            }

            try
            {
                textBox_Message.Clear();

                // Get the path of the file with the extension of the image file in an array.
                string[] arrayImgPath = getFilePathInDir();

                // Initialize list for output to DataGridView.
                ocrResultObj.Clear();

                // If the file can not be acquired
                if (arrayImgPath.Length == 0)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG101;
                    return;
                }

                // initialize the control.
                OCRprogressBar.Minimum = 0;
                OCRprogressBar.Maximum = arrayImgPath.Length;
                OCRprogressBar.Value = 0;

                // create folder for cut-out image.
                saveFolderPath = currentDirPath + @"\temp_image\" + DateTime.Now.ToString("yyyyMMddHHmmss");
                System.IO.Directory.CreateDirectory(saveFolderPath);

                AllButtonInactive();

                bw.DoWork += new DoWorkEventHandler(backgroundWorker1_DoWork);
                bw.RunWorkerCompleted += new RunWorkerCompletedEventHandler(backgroundWorker1_RunWorkerCompleted);
                bw.WorkerReportsProgress = true;
                bw.ProgressChanged += new ProgressChangedEventHandler(backgroundWorker1_ProgressChanged);

                bw.RunWorkerAsync(arrayImgPath);
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG809;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Occurs when RunWorkerAsync is called.
        /// Instance is created at the time of pressing OCR button.
        /// It does OCR processing asynchronously.
        /// The number of files is set in the argument run the OCR.
        /// Do the identification of the title.
        /// It makes a determination and search of OCR results.
        /// </summary>
        private void backgroundWorker1_DoWork(object sender, DoWorkEventArgs e)
        {

            string[] arrayImgPath = (string[])e.Argument;

            String tempName = string.Empty;

            int count = 0;

            try
            {
                foreach (string path in arrayImgPath)
                {
                    Bitmap imageForOcr = new Bitmap(path);
                    List<KeywordsElement> keyElm = null;

                    page = engineE.Process(imageForOcr);
                    ri = page.GetIterator();
                    if (ri.GetText(PageIteratorLevel.TextLine) != null)
                    {
                        // Title identification
                        foreach (DefiniitonElement def in defElmList)
                        {
                            // Get a string of top line.
                            String str = ri.GetText(PageIteratorLevel.TextLine);

                            // If the title is included
                            if (str.Contains(def.id) == true)
                            {
                                // Set a keyword list.
                                tempName = def.id;
                                keyElm = def.Keywords;
                                ri.Dispose();
                                break;
                            }
                        }
                    }

                    // If the title is not contained in the OCR results
                    if (keyElm == null)
                    {
                        // Set unmatched
                        ocrResultObj.Add(new DataGridViewObj(System.IO.Path.GetFileName(path), "UNMATCH", "UNMATCH", "UNMATCH", "UNMATCH", null));
                        if (!ri.IsDisposed)
                        {
                            ri.Dispose();
                        }

                        if (!page.IsDisposed)
                        {
                            page.Dispose();
                        }
                    }
                    else
                    {
                        foreach (KeywordsElement elm in keyElm)
                        {
                            if (ri.IsDisposed)
                            {
                                ri = page.GetIterator();
                            }

                            DataGridViewObj dgvo = TesseractOcr(imageForOcr, System.IO.Path.GetFileName(path), saveFolderPath, elm, tempName);
                            ocrResultObj.Add(dgvo);
                            ri.Dispose();
                        }
                        imageForOcr.Dispose();
                        page.Dispose();
                        System.GC.Collect();
                    }
                    bw.ReportProgress(count++);
                }

            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG804;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Occurs when ReportProgress is called.
        /// Instance is created at the time of pressing OCR button.
        /// It sets ProgressPercentage in asynchronously.
        /// </summary>
        private void backgroundWorker1_ProgressChanged(object sender, ProgressChangedEventArgs e)
        {
            OCRprogressBar.Value = e.ProgressPercentage;
        }

        /// <summary>
        /// Occurs when the background operation has completed, has been canceled, or has raised an exception.
        /// Initializes the datagridview, and displays the OCR results.
        /// Of each control that was impossible to control during the asynchronous processing start return even I do.
        /// </summary>
        private void backgroundWorker1_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
        {
            dataGridView_OCRResult.SuspendLayout();

            dataGridView_OCRResult.Rows.Clear();

            foreach (DataGridViewObj dgobj in ocrResultObj)
            {
                dataGridView_OCRResult.Rows.Add("DELETE", dgobj.templateName, dgobj.fileName, dgobj.result, dgobj.keyword, dgobj.relatedWord, dgobj.relatedImg, "RE-OCR");
            }

            dataGridView_OCRResult.ResumeLayout();

            if (!ri.IsDisposed)
            {
                ri.Dispose();
            }

            if (!page.IsDisposed)
            {
                page.Dispose();
            }

            OCRprogressBar.Value = 0;

            getFileItemInDir(ocrFolderPath);

            var items = listView_FolderPath.Items;

            for (int i = 0; i < items.Count; i++)
            {
                foreach (DataGridViewRow row in dataGridView_OCRResult.Rows)
                {
                    if ((string)row.Cells["FileName"].Value == items[i].Text)
                    {
                        items[i].SubItems.Add((string)row.Cells["TemplateTitle"].Value);
                        break;
                    }
                }
            }

            listView_FolderPath.AutoResizeColumns(ColumnHeaderAutoResizeStyle.ColumnContent);

            AllSelect();

            AllButtonActive();

            textBox_Message.ForeColor = Color.Black;

            textBox_Message.Text = Properties.Resources.MSG002;
        }

        /// <summary>
        /// Occurs when the CREATE FILE button is clicked.
        /// It is once OCR is run on a form, 
        /// and when the image files under the selected folder is present, 
        /// I get the items you need to get the OCR result from the list view in the tab page to the file name.
        /// Then it gets the string attached value to items that fall from the data grid view, 
        /// and the newly generated file that you append a value to the original file.
        /// ※In this development, it is in the wake of the upload request issued to iAD.
        /// </summary>
        private void CreateFileButton_Click(object sender, EventArgs e)
        {
            string saveFolder = string.Empty;

            string savePath = string.Empty;

            textBox_Message.Clear();

            // Get the path of the file that is checked in the list view.
            string[] arraySelectedImagePath = getCheckFilePathInDir();

            // Use the registration completion dialog output
            string[] arraySaveFileName = new string[arraySelectedImagePath.Length];

            try
            {
                if (arraySelectedImagePath.Length == 0 || listView_FolderPath.Items.Count == 0)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG117;
                    return;
                }

                ret = Common.CheckInputTreeNode(treeview_TreeForiAD.SelectedNode);

                // If the folder does not exist
                if (ret != 0)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG110;
                    return;
                }

                saveFolder = treeview_TreeForiAD.SelectedNode.FullPath;

                // input check for DataGridView
                ret = CheckOCRResult();

                // If the data does not exist in the DataGridView.
                if (ret == 1)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG118;
                    return;
                }
                // If the RelationWord does not exist in the DataGridView.
                else if (ret == 2)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG119;
                    return;
                }

                // "file name append" check
                foreach (int i in appendCount)
                {
                    if (i >= 1)
                    {
                        DialogResult result = MessageBox.Show(Properties.Resources.MSG705,
                                                    Properties.Resources.TTL101,
                                                    MessageBoxButtons.YesNo,
                                                    MessageBoxIcon.Exclamation);

                        if (result == DialogResult.No)
                        {
                            return;
                        }
                        else if (result == DialogResult.Yes)
                        {
                            break;
                        }
                    }
                }

                bool thumbnailFlag = false;

                for (int i = 0; i < arraySelectedImagePath.Length; i++)
                {
                    ret = Common.CheckFileSize(arraySelectedImagePath[i]);

                    if (ret != 0)
                    {
                        thumbnailFlag = true;

                        Bitmap image = new Bitmap(arraySelectedImagePath[i]);

                        image.SetResolution(100.0F, 100.0F);

                        saveFolderPath = currentDirPath + @"\temp_image\" + DateTime.Now.ToString("yyyyMMddHHmmss");
                        System.IO.Directory.CreateDirectory(saveFolderPath);

                        string tmpFileName = Path.GetFileName(arraySelectedImagePath[i]);
                        string tmpImgPath = saveFolderPath + @"\" + tmpFileName;
                        image.Save(tmpImgPath);

                        ret = Common.CheckFileSize(tmpImgPath);
                        image.Dispose();

                        if (ret != 0)
                        {
                            textBox_Message.ForeColor = Color.Red;
                            textBox_Message.Text = Properties.Resources.MSG105;
                            return;
                        }

                        arraySelectedImagePath[i] = tmpImgPath;
                    }

                }

                if (thumbnailFlag)
                {
                    DialogResult result = MessageBox.Show(Properties.Resources.MSG701,
                                                    Properties.Resources.TTL101,
                                                    MessageBoxButtons.YesNo,
                                                    MessageBoxIcon.Exclamation);

                    if (result == DialogResult.No)
                    {
                        return;
                    }
                }

                AllButtonInactive();

                OCRprogressBar.Minimum = 0;
                OCRprogressBar.Maximum = arraySelectedImagePath.Length;
                OCRprogressBar.Value = 0;
#if _DEBUG_LOCAL
                saveFolder = @"C:\" + saveFolder;
                ret = Common.CheckFileExistence(saveFolder);
                if (ret != 0)
                {
                    System.IO.Directory.CreateDirectory(saveFolder);
                }
#endif

                // Document name list for new registration
                List<string> strNewFileNameList = new List<string>();

                // Document name list for updating registration
                List<string> strUpdateFileNameList = new List<string>();

                // Document ID list for updating registration
                List<string> strUpdateFileIDList = new List<string>();

                // Document path list for new registration
                List<string> strUploadFilePathListNew = new List<string>();

                // Document path list for updating registration
                List<string> strUploadFilePathListUpdate = new List<string>();

                // Attribute CSV path list for new registration
                List<string> strCSVFilePathListNew = new List<string>();

                // Attribute CSV path list for updating registration
                List<string> strCSVFilePathListUpdate = new List<string>();

                for (int i = 0; i < arraySelectedImagePath.Length; i++)
                {
                    OCRprogressBar.Value++;

                    string strNowSearchFileName = Path.GetFileName(arraySelectedImagePath[i]);
                    string tmpFileName = "_" + strNowSearchFileName;
                    DataTable dtData = new DataTable();
                    dtData.Columns.Add("attibuteID", typeof(String));
                    dtData.Columns.Add("attibuteData", typeof(String));

                    foreach (DataGridViewRow row in dataGridView_OCRResult.Rows)
                    {
                        if ((string)row.Cells["FileName"].Value == strNowSearchFileName)
                        {
                            if ((string)row.Cells["Result"].Value != "UNMATCH")
                            {
                                DataRow dr = dtData.NewRow();
                                dr["attibuteID"] = getAttributeID((string)row.Cells["Keyword"].Value);

                                if (row.Cells["RelationWord"].Value == null)
                                {
                                    dr["attibuteData"] = "";    // Empty data
                                }
                                else
                                { 
                                    dr["attibuteData"] = (string)row.Cells["RelationWord"].Value;
                                }

                                dtData.Rows.Add(dr);

                                if (appendItemKey.Contains((string)row.Cells["Keyword"].Value))
                                {
                                    string tmpTextInCell = (string)row.Cells["RelationWord"].Value;

                                    tmpTextInCell = Common.DeleteNewLine(tmpTextInCell);
                                    tmpTextInCell = tmpTextInCell.Trim();

                                    ret = Common.CheckInvalidChars(tmpTextInCell);
                                    if (ret != -1)
                                    {
                                        dataGridView_OCRResult.CurrentCell = row.Cells["RelationWord"];

                                        textBox_Message.ForeColor = Color.Red;

                                        textBox_Message.Text = Properties.Resources.MSG120 + "(" + tmpTextInCell[ret].ToString() + ")";
                                        return;
                                    }

                                    tmpFileName = tmpTextInCell + tmpFileName;
                                }
                                else
                                {
                                    continue;
                                }
                            }

                            // Check for duplicate file names
                            if (arraySaveFileName.Contains(tmpFileName))
                            {
                                textBox_Message.ForeColor = Color.Red;
                                textBox_Message.Text = Properties.Resources.MSG121;
                                return;
                            }

                            arraySaveFileName[i] = tmpFileName;
                            savePath = saveFolder + @"\" + tmpFileName;
                        }
                    }

#if _DEBUG_LOCAL

                    savePath = saveFolder + @"\" + tmpFileName;

                    ret = Common.CheckFileNameLength(savePath);

                    if (ret != 0)
                    {
                        textBox_Message.ForeColor = Color.Red;
                        textBox_Message.Text = Properties.Resources.MSG102;
                        return;
                    }
#endif
                    
                    string csvFilePath = saveAttributeCSV(dtData, tmpFileName);

                    bool updateFlag = false;

                    NodeInfo info = Common.GetDuplicateFile(treeview_TreeForiAD.SelectedNode.Nodes,
                                                            tmpFileName,
                                                            ((NodeInfo)treeview_TreeForiAD.SelectedNode.Tag).Type);
                    if (info != null)
                    {
                        updateFlag = true;

                        //Console.WriteLine("strName: " + strNames[1]);
                        strUpdateFileNameList.Add(tmpFileName);

                        //Console.WriteLine("ID: " + info.Id);
                        strUpdateFileIDList.Add(info.Id);

                        strUploadFilePathListUpdate.Add(arraySelectedImagePath[i]);

                        //Console.WriteLine("csvFilePath: " + csvFilePath);
                        strCSVFilePathListUpdate.Add(csvFilePath);
                    }

                    if (!updateFlag)
                    {
                        //Console.WriteLine("tmpFileName: " + tmpFileName);
                        strNewFileNameList.Add(tmpFileName);

                        strUploadFilePathListNew.Add(arraySelectedImagePath[i]);

                        //Console.WriteLine("csvFilePath: " + csvFilePath);
                        strCSVFilePathListNew.Add(csvFilePath);
                    }

                }

                if (strUploadFilePathListUpdate.Count > 0)
                {
                    DialogResult objDialogResult = MessageBox.Show(Properties.Resources.MSG703,
                                                    Properties.Resources.TTL101,
                                                    MessageBoxButtons.YesNo,
                                                    MessageBoxIcon.Exclamation);
                    if (objDialogResult == DialogResult.No)
                    {                       
                        strUpdateFileNameList = new List<string>();
                        strUploadFilePathListUpdate = new List<string>();
                        strCSVFilePathListUpdate = new List<string>();

                        if (strUploadFilePathListNew.Count == 0)
                        {
                            textBox_Message.ForeColor = Color.Red;
                            textBox_Message.Text = Properties.Resources.MSG122;
                            return;
                        }
                    }
                }

                string strNewFolderName = null;
                string strID = null;
                NodeInfo objNodeInfo = new NodeInfo();

                objNodeInfo = (NodeInfo)treeview_TreeForiAD.SelectedNode.Tag;
                
                if (objNodeInfo.Type == "NewFolder")
                {
                    TreeNode objParentNode = treeview_TreeForiAD.SelectedNode.Parent;
                    NodeInfo objNodeInfoParent = (NodeInfo)objParentNode.Tag;
                    //Console.WriteLine("objNodeInfoParent.Id: " + objNodeInfoParent.Id);
                    //Console.WriteLine("objNodeInfoParent.Name: " + objNodeInfoParent.Name);

                    strID = objNodeInfoParent.Id;

                    string strFullPath = treeview_TreeForiAD.SelectedNode.FullPath;

                    string[] strArrayData = strFullPath.Split('\\');

                    strNewFolderName = strArrayData[strArrayData.Length - 1];
                }
                else
                {
                    strID = objNodeInfo.Id;
                }

#if _DEBUG_LOCAL
                 
                for (int i = 0; i < strUploadFilePathListUpdate.Count; i++)
                {
                    savePath = System.IO.Path.GetDirectoryName(savePath) + @"\" + strUpdateFileNameList[i];
                    Common.SaveImageFile(strUploadFilePathListUpdate[i], savePath);
                }

                for (int i = 0; i < strUploadFilePathListNew.Count; i++)
                {
                    savePath = System.IO.Path.GetDirectoryName(savePath) + @"\" + strNewFileNameList[i];
                    Common.SaveImageFile(strUploadFilePathListNew[i], savePath);
                }

                ret = 0;

#else
                ret = Common.RegDocumentFTP(strID,                       // object ID
                                            strNewFolderName,            // Folder name for new create
                                            strNewFileNameList,          // Document name list for new registration
                                            strUpdateFileNameList,       // Document name list for updating registration
                                            strUpdateFileIDList,         // Document ID list for updating registration
                                            strUploadFilePathListNew,    // Document path list for new registration
                                            strUploadFilePathListUpdate, // Document path list for updating registration
                                            strCSVFilePathListNew,       // Attribute CSV path list for new registration
                                            strCSVFilePathListUpdate);   // Attribute CSV path list for updating registration
#endif
                if (ret == 0)
                {
                    saveFolder = treeview_TreeForiAD.SelectedNode.FullPath;

                    Common.GetDocuments(treeview_TreeForiAD);

                    treeview_TreeForiAD.Nodes[0].EnsureVisible();
                }

                string strUploadComplete = string.Empty;
                strUploadComplete = "Save Folder:\r\n" + saveFolder + "\\\r\n\r\nSave Files:";
                foreach (string str in strNewFileNameList)
                {
                    strUploadComplete += "\r\n" + str;
                }
                foreach (string str in strUpdateFileNameList)
                {
                    strUploadComplete += "\r\n" + str;
                }

                MessageBox.Show(strUploadComplete,
                            Properties.Resources.TTL001,
                                MessageBoxButtons.OK,
                                MessageBoxIcon.Information);

                textBox_Message.ForeColor = Color.Black;

                textBox_Message.Text = Properties.Resources.MSG003;
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG816;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
            finally
            {
                AllButtonActive();
                OCRprogressBar.Value = 0;
            }
        }

        /// <summary>
        /// Occurs when the Individual OCR button is clicked.
        /// Launch the form for IndividualOCR in Modal
        /// </summary>
        private void IndividualOCRButton_Click(object sender, EventArgs e)
        {
            Form modalDialog = new IndividualOCR();
            this.Visible = false;
            DialogResult result = modalDialog.ShowDialog();
            this.Visible = true;
            this.Activate();

        }

        /// <summary>
        /// Occurs when the Exit button is clicked.
        /// Quits the application.
        /// </summary>
        private void ExitButton_Click(object sender, EventArgs e)
        {
            this.Close();
        }

        /// <summary>
        /// Occurs when the SELECT ALL button is clicked.
        /// Call the whole selection process.
        /// </summary>
        private void SelectAllButton_Click(object sender, EventArgs e)
        {
            AllSelect();
        }

        /// <summary>
        /// Occurs when the DESELECT ALL button is clicked.
        /// Totally deselect the list view.
        /// </summary>
        private void DeselectAllButton_Click(object sender, EventArgs e)
        {
            foreach (System.Windows.Forms.ListViewItem item in this.listView_FolderPath.Items)
            {
                item.Checked = false;
            }
        }

        #endregion Event

        /// <summary>
        /// It is called from the asynchronous processing, run the OCR recognition for the specified image.
        /// Verification of the actual OCR and OCR results are performed by another method,
        /// Here determines whether the result is obtained that meets the content defined.
        /// Results Depending on the presence or absence of, 
        /// and controls the contents of the return value (object to be displayed in the data grid view).
        /// </summary>
        /// <param name="tesBmp">OCR target image(Bitmap type)</param>
        /// <param name="fileName">The file name of the OCR target</param>
        /// <param name="path">Save path of the file to be created for display</param>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <param name="tempName">Form ID(The name of the form definition)</param>
        /// <returns>Object of DataGridViewObj type)</returns>
        private DataGridViewObj TesseractOcr(Bitmap tesBmp, string fileName, string path, KeywordsElement elm, string tempName)
        {
            DataGridViewObj dObj = new DataGridViewObj(string.Empty, string.Empty, string.Empty, string.Empty, string.Empty, null);
            OcrByTessResultObj obj = new OcrByTessResultObj(string.Empty, string.Empty, string.Empty, Rectangle.Empty);

            obj = ExtractWordsByTesseract(elm);

            if (obj.result == "OK")
            {
                Bitmap bmpOrg = new Bitmap(tesBmp);
                Bitmap bmpNew = bmpOrg.Clone(obj.rectCutArea, bmpOrg.PixelFormat);

                string imgPath = path + @"\" + DateTime.Now.ToString("yyyyMMddHHmmssfff") + ".tif";
                bmpNew.Save(imgPath, System.Drawing.Imaging.ImageFormat.Tiff);

                System.IO.FileStream fs = new System.IO.FileStream(imgPath, System.IO.FileMode.Open, FileAccess.Read);

                Image imgNew = Image.FromStream(fs);
                fs.Close();

                dObj = new DataGridViewObj(fileName, tempName, obj.result, obj.keyword, obj.relatedWord, imgNew);

                bmpNew.Dispose();
                bmpOrg.Dispose();
                System.GC.Collect();
            }
            else
            {
                dObj = new DataGridViewObj(fileName, tempName, obj.result, obj.keyword, obj.relatedWord, null);
            }

            return dObj;
        }

        /// <summary>
        /// It is called from the asynchronous processing, and analyze the results of the OCR recognition, 
        /// and extracts an OCR recognition result based on configured rules in the definition file.
        /// In the return to OcrByTessResultObj, the search results OK / NG, search keyword, 
        /// a result of the link and keywords, and stores the coordinates.
        /// </summary>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <returns>Object of OcrByTessResultObj type</returns>
        private OcrByTessResultObj ExtractWordsByTesseract(KeywordsElement elm)
        {
            string word = string.Empty;
            string ocrResult = string.Empty;
            Rect keyBounds = Rect.Empty;
            
            ExtractResultObj erobj = new ExtractResultObj(string.Empty, Rectangle.Empty);
            string trimRelatedWord = string.Empty;
            bool hitFlg = false;


            if (elm.ocrMode == "Word")
            {
                level = PageIteratorLevel.Word;
            }
            else
            {
                level = PageIteratorLevel.TextLine;
            }

            if (ri == null)
            {
                OcrByTessResultObj objNG2 = new OcrByTessResultObj("NG", elm.searchWord, "", Rectangle.Empty);
                return objNG2;
            }
              
            do
            {
                word = ri.GetText(level);

                if (word == null)
                {
                    continue;
                }
                if (word.Contains(elm.searchWord))
                {
                    hitFlg = true;

                    ri.TryGetBoundingBox(level, out keyBounds);

                    
                    if (level == PageIteratorLevel.Word)
                    {
                        erobj = ExtractWordUnit(elm, keyBounds);
                    }
                    else if (level == PageIteratorLevel.TextLine)
                    {
                        erobj = ExtractTextLineUnit(elm, keyBounds);
                    }

                    // Delete the line break.
                    trimRelatedWord = Common.DeleteNewLine(erobj.resultStr);

                    if (trimRelatedWord.Length > 0)
                    {
                        ocrResult = "OK";
                    }
                    else
                    {
                        ocrResult = "NG";
                    }

                    break;
                }

            } while (ri.Next(level));
            
            if (hitFlg)
            {
                if (trimRelatedWord.Length > 0 && erobj.resultRect != Rectangle.Empty)
                {
                    OcrByTessResultObj objOK = new OcrByTessResultObj(ocrResult, elm.searchWord, erobj.resultStr, erobj.resultRect);
                    return objOK;
                }
                else
                {
                    OcrByTessResultObj objNG = new OcrByTessResultObj("No hit", elm.searchWord, "", Rectangle.Empty);
                    return objNG;
                }
            }

            OcrByTessResultObj objNG1 = new OcrByTessResultObj("NG", elm.searchWord, "", Rectangle.Empty);
            return objNG1;
        }

        /// <summary>
        /// We analyze the results of OCR recognition by word, 
        /// and extracting relevant character string based on the OCR range set in the definition file.
        /// </summary>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <param name="keyBounds">Coordinate information of the keyword</param>
        /// <returns>Related string</returns>
        private ExtractResultObj ExtractWordUnit(KeywordsElement elm, Rect keyBounds)
        {

            ResultIterator tmpRi = ri;
            Rect rectBounds = Rect.Empty;
            string relatedWord = string.Empty;
            
            ExtractResultObj erobj = new ExtractResultObj(string.Empty, Rectangle.Empty);
            int x1 = int.MaxValue;
            int y1 = int.MaxValue;
            int x2 = 0;
            int y2 = 0;

            do
            {
                relatedWord = tmpRi.GetText(level);
                
                tmpRi.TryGetBoundingBox(level, out rectBounds);
                
                Rect relatedRectBounds = new Rect(keyBounds.X1 + elm.startPointX, keyBounds.Y1 + elm.startPointY, elm.rangeWidth, elm.rangeHeight);
                
                if (relatedRectBounds.X1 <= rectBounds.X1 &&
                    relatedRectBounds.Y1 <= rectBounds.Y1 &&
                    relatedRectBounds.X2 >= rectBounds.X2 &&
                    relatedRectBounds.Y2 >= rectBounds.Y2)
                {   
                    ret = Common.CheckInputStr(erobj.resultStr);
                    if (ret == 0)
                    {
                        erobj.resultStr += " ";
                    }

                    erobj.resultStr += relatedWord;

                    x1 = Math.Min(x1, rectBounds.X1);
                    y1 = Math.Min(y1, rectBounds.Y1);
                    x2 = Math.Max(x2, rectBounds.X2);
                    y2 = Math.Max(y2, rectBounds.Y2);

                    erobj.SetRect(x1, y1, x2 - x1, y2 - y1);
                }

                relatedRectBounds = Rect.Empty;

            } while (tmpRi.Next(level));

            return erobj;
        }

        /// <summary>
        /// We analyze the results of OCR recognition by TextLine, 
        /// and extracting relevant character string based on the OCR range set in the definition file.
        /// </summary>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <param name="keyBounds">Coordinate information of the keyword</param>
        /// <returns>Related string</returns>
        private ExtractResultObj ExtractTextLineUnit(KeywordsElement elm, Rect keyBounds)
        {
            Rect textLineRectBounds = Rect.Empty;
            ResultIterator tmpRi = ri;
            string[] keys = elm.searchWord.Split(' ');

            ExtractResultObj erobj = new ExtractResultObj(string.Empty, Rectangle.Empty);
            int x1 = int.MaxValue;
            int y1 = int.MaxValue;
            int x2 = 0;
            int y2 = 0;

            Rect relatedRectBounds = new Rect(keyBounds.X1 + elm.startPointX, keyBounds.Y1 + elm.startPointY, elm.rangeWidth, elm.rangeHeight);

            do
            {
                tmpRi.TryGetBoundingBox(level, out textLineRectBounds);

                if (relatedRectBounds.Y2 < textLineRectBounds.Y1)
                {
                    break;
                }
                
                else if (relatedRectBounds.Y1 <= textLineRectBounds.Y1 && relatedRectBounds.Height >= textLineRectBounds.Height)
                {
                    String textLineStr = string.Empty;

                    do
                    {
                        string wordStr = string.Empty;
                        Rect wordRectBounds = Rect.Empty;
                        
                        wordStr = tmpRi.GetText(PageIteratorLevel.Word);
                        
                        if (!(keys.Contains(wordStr)))
                        {
                            ret = Common.CheckInputStr(textLineStr);
                            if (ret == 0)
                            {
                                textLineStr += " ";
                            }

                            textLineStr += wordStr;
                            
                            tmpRi.TryGetBoundingBox(PageIteratorLevel.Word, out wordRectBounds);

                            x1 = Math.Min(x1, wordRectBounds.X1);
                            y1 = Math.Min(y1, wordRectBounds.Y1);
                            x2 = Math.Max(x2, wordRectBounds.X2);
                            y2 = Math.Max(y2, wordRectBounds.Y2);

                            erobj.SetRect(x1, y1, x2 - x1, y2 - y1);
                        }
                    } while (tmpRi.Next(level, PageIteratorLevel.Word));

                    // Multi-line support
                    ret = Common.CheckInputStr(erobj.resultStr);
                    if (ret == 0)
                    {
                        erobj.resultStr += "\r\n";
                    }
                    erobj.resultStr += textLineStr;
                }

            } while (tmpRi.Next(level));

            return erobj;
        }

        /// <summary>
        /// Enclose a string in double quotes
        /// </summary>
        /// <param name="field"></param>
        /// <returns></returns>
        private string encloseDoubleQuotes(string field)
        {
            if (field.IndexOf('"') > -1)
            {
                field = field.Replace("\"", "\"\"");
            }
            return "\"" + field + "\"";
        }

        /// <summary>
        /// Create a CSV file for the attribute
        /// </summary>
        /// <param name="dtData"></param>
        /// <param name="filename"></param>
        /// <returns></returns>
        private string saveAttributeCSV(DataTable dtData, string filename)
        {
            string sTempFilePath = Path.GetTempFileName();
            //Console.WriteLine("sTempFilePath: " + sTempFilePath);

            using (StreamWriter sw = new StreamWriter(sTempFilePath, false, Encoding.GetEncoding("Shift-JIS")))
            {
                for (int iRow = 0; iRow < dtData.Rows.Count; iRow++)
                {
                    string sRecord = "";

                    // 1 record creation
                    for (int iCol = 0; iCol < dtData.Columns.Count; iCol++)
                    {
                        string field = encloseDoubleQuotes((string)dtData.Rows[iRow][iCol]);

                        // Line breaks are replaced by a string
                        field = field.Replace("\r\n", "--CRLF--");
                        sRecord += string.Format("{0},", field);
                    }

                    // Remove the end of the line of comma
                    sRecord = sRecord.Remove(sRecord.Length - 1, 1);

                    sw.WriteLine(sRecord);
                }

                for (int iRow = 0; iRow < dtDeletedData.Rows.Count; iRow++)
                {
                    string sRecord = "";

                    for (int iCol = 0; iCol < dtDeletedData.Columns.Count; iCol++)
                    {
                        string field = encloseDoubleQuotes((string)dtDeletedData.Rows[iRow][iCol]);

                        sRecord += string.Format("{0},", field);
                    }

                    // Remove the end of the line of comma
                    sRecord = sRecord.Remove(sRecord.Length - 1, 1);

                    sw.WriteLine(sRecord);
                }

                sw.Close();
            }

            string strCSVFilePath = Path.GetDirectoryName(sTempFilePath) + "\\" + Path.GetFileNameWithoutExtension(filename) + ".csv";
            //Console.WriteLine("strCSVFilePath" + strCSVFilePath);

            File.Copy(sTempFilePath, strCSVFilePath, true);

            return strCSVFilePath;
        }

        /// <summary>
        /// gets the attribute ID
        /// </summary>
        /// <param name="strKeyword"></param>
        /// <returns></returns>
        private string getAttributeID(string strKeyword)
        {
            string strAttributeID = null;

            //Console.WriteLine("getAttributeID() START");

            foreach (DefiniitonElement def in defElmList)
            {
                foreach (KeywordsElement keyElm in def.Keywords)
                {
                    string strkeyElmSearchWord = keyElm.searchWord;

                    if (strKeyword == strkeyElmSearchWord)
                    {
                        strAttributeID = keyElm.attributeID;
                        break;
                    }
                }

                if (strAttributeID != null) break;
            }

            //Console.WriteLine("strAttributeID: " + strAttributeID);
            //Console.WriteLine("getAttributeID() END");

            return strAttributeID;
        }

        /// <summary>
        /// Input check of the datagridview.
        /// <returns>Check result</returns>
        /// </summary>
        private int CheckOCRResult()
        {
            
            if (dataGridView_OCRResult.Rows.Count == 0)
            {   
                return 1;
            }

            string relationWord = string.Empty;

            foreach (DataGridViewRow row in dataGridView_OCRResult.Rows)
            {
                if (appendItemKey.Contains((string)row.Cells["KeyWord"].Value))
                {
                    relationWord = (string)row.Cells["RelationWord"].Value;

                    if (relationWord == null)
                    {
                        return 2;
                    }

                    ret = Common.CheckInputStr(relationWord);

                    if (ret != 0)
                    {
                        return 2;
                    }
                }
            }

            return 0;
        }

        /// <summary>
        /// Select all of the ListViewItem.
        /// </summary>
        private void AllSelect()
        {
            foreach (System.Windows.Forms.ListViewItem item in this.listView_FolderPath.Items)
            {
                item.Checked = true;
            }
        }

        /// <summary>
        /// Occurs when the Delete button in DataGridView is clicked.
        /// It displays the delete confirmation message to delete the selected row if there is no problem.
        /// </summary>
        private void DeleteButton_Click(DataGridView sender, DataGridViewCellEventArgs e)
        {
            textBox_Message.Clear();

            if (e.RowIndex > -1)
            {
                DialogResult drRet = MessageBox.Show(Properties.Resources.MSG704,
                                                Properties.Resources.TTL101,
                                                MessageBoxButtons.YesNo,
                                                MessageBoxIcon.Exclamation);
                if (drRet == DialogResult.Yes)
                {
                    DataRow dr = dtDeletedData.NewRow();
                    dr["attibuteID"] = getAttributeID((string)dataGridView_OCRResult.Rows[e.RowIndex].Cells["Keyword"].Value);
                    dr["attibuteData"] = "";
                    dtDeletedData.Rows.Add(dr);

                    dataGridView_OCRResult.Rows.RemoveAt(e.RowIndex);
                }
            }
        }

        /// <summary>
        /// Occurs when the OCR button in DataGridView is clicked.
        /// Show RE-OCR(OCRWindow) screen.
        /// </summary>
        private void ReOCRButton_Click(DataGridView sender, DataGridViewCellEventArgs e)
        {
            textBox_Message.Clear();

            try
            {
                if (e.RowIndex > -1)
                {
                    string argPath = ocrFolderPath + @"\" + sender.CurrentRow.Cells[2].Value;

                    ret = Common.CheckFileExistence(argPath);

                    if (ret != 0)
                    {
                        textBox_Message.ForeColor = Color.Red;
                        textBox_Message.Text = Properties.Resources.MSG101;
                        return;
                    }

                    Bitmap bmp = new Bitmap(argPath);

                    ret = Common.CheckDpiAndSize(bmp);

                    if (ret != 0)
                    {
                        textBox_Message.ForeColor = Color.Red;
                        textBox_Message.Text = Properties.Resources.MSG105;
                        return;
                    }

                    bmp.Dispose();

                    string receiveText = OCRWindow.ShowMiniForm(argPath);

                    if (receiveText != string.Empty && receiveText != null)
                    {
                        sender.CurrentRow.Cells["RelationWord"].Value = receiveText;
                    }
                }
            }
            catch (OutOfMemoryException ex)
            {                
                string message = Properties.Resources.MSG803;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG818;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Sets the inactive to all button/DataGridView/ListView.
        /// </summary>
        private void AllButtonInactive()
        {
            ScanButton.Enabled = false;
            OCRButton.Enabled = false;
            CreateFileButton.Enabled = false;
            IndividualOCRButton.Enabled = false;
            ExitButton.Enabled = false;
            SelectAllButton.Enabled = false;
            DeselectAllButton.Enabled = false;
            dataGridView_OCRResult.Enabled = false;
            listView_FolderPath.Enabled = false;
        }

        /// <summary>
        /// Sets the active to all button/DataGridView/ListView.
        /// </summary>
        private void AllButtonActive()
        {
            ScanButton.Enabled = true;
            OCRButton.Enabled = true;
            CreateFileButton.Enabled = true;
            IndividualOCRButton.Enabled = true;
            ExitButton.Enabled = true;
            SelectAllButton.Enabled = true;
            DeselectAllButton.Enabled = true;
            dataGridView_OCRResult.Enabled = true;
            listView_FolderPath.Enabled = true;
        }

        /// <summary>
        /// Returns the names of files (including their paths) in the specified directory.
        /// List of the acquired file is set to the member variable.
        /// Displays the folder path in the text box.
        /// To add a file name that you get in the list view.
        /// </summary>
        /// <param name="path">directory path</param>
        private void getFileItemInDir(string path)
        {
            ret = Common.CheckDirectoryExistence(path);

            if (ret != 0)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG116;
                return;
            }

            listView_FolderPath.Items.Clear();

            string[] files = System.IO.Directory.GetFiles(path);

            List<string> strList = new List<string>();

            for (int i = 0; i < files.Length; i++)
            {
                if (System.IO.Path.GetExtension(files[i]) == ".png" ||
                    System.IO.Path.GetExtension(files[i]) == ".gif" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpg" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpeg" ||
                    System.IO.Path.GetExtension(files[i]) == ".bmp" ||
                    System.IO.Path.GetExtension(files[i]) == ".dib" ||
                    System.IO.Path.GetExtension(files[i]) == ".tif" ||
                    System.IO.Path.GetExtension(files[i]) == ".tiff" )
                {
                    strList.Add(System.IO.Path.GetFileName(files[i]));
                }
            }

            textBox_FolderPath.Text = path;

            foreach (string s in strList)
            {
                listView_FolderPath.Items.Add(s);
            }

            listView_FolderPath.AutoResizeColumns(ColumnHeaderAutoResizeStyle.ColumnContent);
        }

        /// <summary>
        /// Based on the folder path that is displayed in the text box,
        /// Get the path of the file with the specified extension under the folder.
        /// and it returns the obtained file path as an array of type string.
        /// </summary>
        /// <returns>Image file path array of choice in under the folder</returns>
        private string[] getFilePathInDir()
        {
            ocrFolderPath = textBox_FolderPath.Text + @"\";
            string[] files = System.IO.Directory.GetFiles(textBox_FolderPath.Text);
            List<string> strList = new List<string>();

            for (int i = 0; i < files.Length; i++)
            {
                if (System.IO.Path.GetExtension(files[i]) == ".png" ||
                    System.IO.Path.GetExtension(files[i]) == ".gif" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpg" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpeg" ||
                    System.IO.Path.GetExtension(files[i]) == ".bmp" ||
                    System.IO.Path.GetExtension(files[i]) == ".dib" ||
                    System.IO.Path.GetExtension(files[i]) == ".tif" ||
                    System.IO.Path.GetExtension(files[i]) == ".tiff")
                {
                    strList.Add(System.IO.Path.GetFullPath(files[i]));
                }
            }
            return strList.ToArray();
        }

        /// <summary>
        /// Get the path of the file that is checked in the list view.
        /// and it returns the obtained file path as an array of type string.
        /// </summary>
        /// <returns>Image file path array of choice in under the folder</returns>
        private string[] getCheckFilePathInDir()
        {
            string fullpath;
            List<string> strCheckList = new List<string>();

            foreach (ListViewItem item in listView_FolderPath.Items)
            {
                if (item.Checked)
                {
                    fullpath = string.Empty;
                    fullpath = textBox_FolderPath.Text + @"\" + item.Text;
                    strCheckList.Add(fullpath);
                }
            }
            return strCheckList.ToArray();
        }

        /// <summary>
        /// Change the window size.
        /// </summary>
        private void SetWindowSize()
        {
            int h, w;

            // The height of the display
            h = System.Windows.Forms.Screen.GetBounds(this).Height;
            // The width of the display
            w = System.Windows.Forms.Screen.GetBounds(this).Width;

            if (this.Width > w)
            {
                this.Width = Screen.GetBounds(this).Width - 50;
            }

            if (this.Height > h)
            {
                this.Height = Screen.GetBounds(this).Height - 50;
            }
        }

        /// <summary>
        /// Initialize the DataGridView.
        /// </summary>
        private void InitDataGridView()
        {

            // The row heights adjust to fit the contents of all cells in the rows, including header cells. 
            dataGridView_OCRResult.AutoSizeRowsMode = DataGridViewAutoSizeRowsMode.AllCells;

            dataGridView_OCRResult.Columns["RelationWord"].DefaultCellStyle.WrapMode =
                DataGridViewTriState.True;

            dataGridView_OCRResult.Columns["RelationImage"].DefaultCellStyle.Alignment =
                DataGridViewContentAlignment.MiddleLeft;
        }

        /// <summary>
        /// Initialize the TabControl.
        /// </summary>
        private void InitTabControl()
        {
            tabControl_OCRDefinition.TabPages.Clear();

            foreach (DefiniitonElement def in defElmList)
            {
                int tmpAppendCount = 0;

                TabPage tp = new TabPage(def.id);
                tp.AutoScroll = true;

                ListView lv = new ListView();
                lv.View = View.Details;
                lv.Name = def.id;
                lv.GridLines = true;
                lv.Scrollable = true;

                tp.Controls.Add(lv);
                tabControl_OCRDefinition.TabPages.Add(tp);

                lv.Height = tabControl_OCRDefinition.Height;
                lv.Width = tabControl_OCRDefinition.Width;

                lv.Columns.Add("KeyWord");
                lv.Columns.Add("Append");
                lv.Columns.Add("Mode");

                foreach (KeywordsElement keyElm in def.Keywords)
                {
                    ListViewItem items = new ListViewItem();
                    items.Text = keyElm.searchWord;

                    // "append flag" is true
                    if (keyElm.apndFlg)
                    {
                        tmpAppendCount++;

                        if (tmpAppendCount <= 1)
                        {
                            // Saves the keyword.
                            appendItemKey.Add(keyElm.searchWord);
                        }
                    }

                    items.SubItems.Add(keyElm.apndFlg.ToString());
                    items.SubItems.Add(keyElm.ocrMode);

                    lv.Items.Add(items);
                }

                appendCount.Add(tmpAppendCount);
            }
        }

        /// <summary>
        /// Read the OCR definition file.
        /// </summary>
        private void GetOCRDefinitions()
        {
            try
            {
                System.IO.FileStream fs = new System.IO.FileStream(@strDefPath, System.IO.FileMode.Open);

                System.Xml.Serialization.XmlSerializer serializer = new System.Xml.Serialization.XmlSerializer(typeof(Definiitons));

                Definiitons definitions = (Definiitons)serializer.Deserialize(fs);

                foreach (DefiniitonElement titleElm in definitions.Titles)
                {
                    defElmList.Add(titleElm);
                }

                fs.Close();
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG808;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Initialize the TreeView(treeView_TreeForBatch).
        /// </summary>
        private void treeView_TreeForBatch_InitTree()
        {
            ManagementObject mo = new ManagementObject();

            string[] drives = Environment.GetLogicalDrives();
            foreach (string drive in drives)
            {
                // Get the type of drive
                mo.Path = new ManagementPath("Win32_LogicalDisk='" + drive.TrimEnd('\\') + "'");
                int drivetype = Convert.ToInt32(mo.Properties["DriveType"].Value);

                TreeNode node = new TreeNode();
                switch (drivetype)
                {
                    case 0:
                        // Unable to determine drive
                        continue;
                    case 1:
                        // Root directory does not exist on the drive
                        continue;
                    case 2:
                        // Floppy
                        node = new TreeNode(drive, 4, 4);
                        break;
                    case 3:
                    case 6:
                        // HardDisk
                        node = new TreeNode(drive, 0, 0);
                        break;
                    case 4:
                        // Network
                        node = new TreeNode(drive, 5, 5);
                        break;
                    case 5:
                        // CD-ROM
                        node = new TreeNode(drive, 3, 3);
                        break;
                }

                treeView_TreeForBatch.Nodes.Add(node);

                node.Nodes.Add("dummy");
            }
        }

        /// <summary>
        /// Compare the value of the cell as a string.
        /// </summary>
        bool IsTheSameCellValue(int column, int row)
        {

            DataGridViewCell cell1 = dataGridView_OCRResult[column, row];
            DataGridViewCell cell2 = dataGridView_OCRResult[column, row - 1];

            if (cell1.Value == null || cell2.Value == null)
            {
                return false;
            }

            if (cell1.Value.ToString() == cell2.Value.ToString())
            {
                return true;
            }
            else
            {
                return false;
            }
        }

        private void cbo_Language_SelectedIndexChanged(object sender, EventArgs e)
        {

        }

    } // class BatchOCR

    #region For display of DataGridView

    /// <summary>
    /// For display of DataGridView
    /// </summary>
    public class DataGridViewObj
    {
        // OCR file name
        public string fileName = string.Empty;
        // template name
        public string templateName = string.Empty;
        // Result of keyword search(OK/NG)
        public string result = string.Empty;
        // key word
        public string keyword = string.Empty;
        // relation word
        public string relatedWord = string.Empty;
        // cut-out image
        public Image relatedImg = null;

        /// <summary>
        /// DataGridViewObj constructor
        /// </summary>
        public DataGridViewObj(string name, string template, string ocrResult, string key, string relation, Image img)
        {
            fileName = name;
            templateName = template;
            result = ocrResult;
            keyword = key;
            relatedWord = relation;
            relatedImg = img;
        }
    }

    #endregion For display of DataGridView

    #region Object that contains the OCR result

    /// <summary>
    /// Object that contains the OCR result
    /// </summary>
    public class OcrByTessResultObj
    {
        // Result of keyword search(OK/NG)
        public string result = string.Empty;
        // keyword
        public string keyword = string.Empty;
        // relation word
        public string relatedWord = string.Empty;
        // Coordinates attached string to OCR result
        public Rectangle rectCutArea = Rectangle.Empty;

        /// <summary>
        /// OcrByTessResultObj constructor
        /// </summary>
        public OcrByTessResultObj(string ocrResult, string key,string relation, Rectangle rect)
        {
            result = ocrResult;
            keyword = key;
            relatedWord = relation;
            rectCutArea = rect;
        }
    }

    #endregion Object that contains the OCR result

    #region Object that contains the extraction results

    /// <summary>
    /// Object that contains the extraction results
    /// </summary>
    public class ExtractResultObj
    {
        public string resultStr = string.Empty;
        public Rectangle resultRect = Rectangle.Empty;

        /// <summary>
        /// ExtractResultObj constructor
        /// </summary>
        public ExtractResultObj(string str, Rectangle rect)
        {
            resultStr = str;
            resultRect = rect;
        }
        public void SetRect(int x, int y, int width, int height)
        {
            resultRect.X = x;
            resultRect.Y = y;
            resultRect.Width = width;
            resultRect.Height = height;
        }
    }

    #endregion Object that contains the extraction results

    #region Element of OCR definition XML file

    /// <summary>
    /// Root element of OCR definition XML file
    /// </summary>
    [System.Xml.Serialization.XmlRoot("definitions")]
    public class Definiitons
    {
        /// <summary>
        /// Form definition
        /// </summary>
        [System.Xml.Serialization.XmlElement("title")]
        public System.Collections.Generic.List<imgDispAndRecog.DefiniitonElement> Titles { get; set; }
    }

    /// <summary>
    /// Element of OCR definition XML file(It is created for each form definition)
    /// </summary>
    public class DefiniitonElement
    {
        /// <summary>
        /// Elements of each form definition
        /// ID
        /// </summary>
        [System.Xml.Serialization.XmlAttribute("id")]
        public String id { get; set; }

        /// <summary>
        /// Elements of each form definition
        /// keyword
        /// </summary>
        [System.Xml.Serialization.XmlElement("keyword")]
        public System.Collections.Generic.List<imgDispAndRecog.KeywordsElement> Keywords { get; set; }
    }

    /// <summary>
    /// Element of OCR definition XML file(It is created for each one item in the form definition)
    /// </summary>
    public class KeywordsElement
    {
        /// <summary>
        /// keyword id
        /// </summary>
        [System.Xml.Serialization.XmlAttribute("id")]
        public String id { get; set; }
        
        /// <summary>
        /// search word
        /// </summary>
        [System.Xml.Serialization.XmlElement("searchWord")]
        public String searchWord { get; set; }

        /// <summary>
        /// attribute ID
        /// </summary>
        [System.Xml.Serialization.XmlElement("attributeID")]
        public String attributeID { get; set; }

        /// <summary>
        /// Additional necessity to file name
        /// </summary>
        [System.Xml.Serialization.XmlElement("append")]
        public Boolean apndFlg { get; set; }

        /// <summary>
        /// OCR Mode
        /// </summary>
        [System.Xml.Serialization.XmlElement("ocrMode")]
        public String ocrMode { get; set; }

        /// <summary>
        /// Location of the relevant string.
        /// The x-coordinate of the top-left corner of the rectangle.
        /// The y-coordinate of the top-left corner of the rectangle.
        /// </summary>
        [System.Xml.Serialization.XmlElement("startPointX")]
        public int startPointX { get; set; }

        [System.Xml.Serialization.XmlElement("startPointY")]
        public int startPointY { get; set; }

        /// <summary>
        /// Location of the relevant string.
        /// The width of the rectangle.
        /// The height of the rectangle.
        /// </summary>
        [System.Xml.Serialization.XmlElement("Width")]
        public ushort rangeWidth { get; set; }

        [System.Xml.Serialization.XmlElement("Height")]
        public ushort rangeHeight { get; set; }
    }

    #endregion using NTTDATA.FinaPrexiOCR.Common;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Collections.Specialized;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Management;
using System.Net;
using System.Text;
using System.Windows.Forms;
using System.Xml;
using Tesseract;

namespace imgDispAndRecog
{
    /// <summary>
    /// BatchOCR
    /// </summary>
    public partial class BatchOCR : Form
    {

        /// <summary>
        /// EXlog4net object
        /// </summary>
        private static EXlog4net m_objLogger;

        // The default folder path
        private string strHomeDirPath = Common.strHomeDirPath;

        // The default form definition path
        private string strDefPath = Common.strDefPath;

        private DirectoryInfo di;

        private string nodePathClient = string.Empty;
        private string nodeNameClient = string.Empty;
        private string nodePathiAD = string.Empty;
        
        // tesseract-OCR object
        static private String strTessLang = "eng";
        protected TesseractEngine engineE = new TesseractEngine(@".\Tesseract-OCR\tessdata",
                strTessLang, EngineMode.Default, String.Empty);
        
        static private PageIteratorLevel level = PageIteratorLevel.TextLine;

        private Page page = null;
        private ResultIterator ri = null;

        // list for form difinition information.
        private List<DefiniitonElement> defElmList = new List<DefiniitonElement>();

        // list for output to DataGridView
        private List<DataGridViewObj> ocrResultObj = new List<DataGridViewObj>();

        // keyword list (It has a file name additional flags.)
        private List<String> appendItemKey = new List<string>();

        // list for double check (a file name additional flags)
        private List<int> appendCount = new List<int>();

        private BackgroundWorker bw;

        // OCR directory path
        private String ocrFolderPath = string.Empty;
        
        private String currentDirPath = System.IO.Directory.GetCurrentDirectory();

        // directory For cut-out image.
        private String saveFolderPath = string.Empty;

        // return value judgement
        private int ret = 0;

        /// <summary>
        /// deleted line's attribute data(empty data)
        /// </summary>
        private DataTable dtDeletedData = null;

        /// <summary>
        /// BatchOCR constructor
        /// </summary>
        public BatchOCR()
        {
            InitializeComponent();

            m_objLogger = EXlog4net.GetLogger(typeof(BatchOCR).FullName);
        }

        /// <summary>
        /// Disable Close Button and Alt-F4 from Title bar of a Window.
        /// </summary>
        protected override CreateParams CreateParams
        {
            get
            {
                CreateParams cp = base.CreateParams;
                cp.ClassStyle = cp.ClassStyle | 0x200;
                return cp;
            }
        }

        #region Event

        /// <summary>
        /// Load the OCR definition file and initializes the form.
        /// </summary>
        private void BatchOCR_Load(object sender, EventArgs e)
        {
            // If the window is larger than the display size, reduce the display width.
            SetWindowSize();

            // load the ocr difinition file.
            GetOCRDefinitions();
            InitTabControl();
            // Expansion of the tree view
            treeView_TreeForBatch.BeforeExpand += new TreeViewCancelEventHandler(treeView_TreeForBatch_BeforeExpand);

            treeView_TreeForBatch.Sorted = true;

            treeView_TreeForBatch_InitTree();

            // Gets the list of documents that have been registered.
            Common.GetDocuments(treeview_TreeForiAD);

            treeview_TreeForiAD.Nodes[0].EnsureVisible();

            listView_FolderPath.View = View.Details;

            //textBox_FolderPath.Text = System.IO.Path.GetFullPath(@strHomeDirPath);

            //ret = Common.CheckDirectoryExistence(textBox_FolderPath.Text);

            //if (ret != 0)
            //{
            //    textBox_FolderPath.Text = @"C:\";
            //}

            getFileItemInDir(textBox_FolderPath.Text);

            //InitTabControl();

            InitDataGridView();

            Common.OCRType = "batch";

            // initializes the dtDeletedData.
            dtDeletedData = new DataTable();
            dtDeletedData.Columns.Add("attibuteID", typeof(String));
            dtDeletedData.Columns.Add("attibuteData", typeof(String));

            this.Activate();
        }

        /// <summary>
        /// Get the subdirectories item list from the full path of the node to expand.
        /// </summary>
        void treeView_TreeForBatch_BeforeExpand(object sender, TreeViewCancelEventArgs e)
        {
            TreeNode tn = e.Node, tn2;
            string d = tn.FullPath;
            tn.Nodes.Clear();
            di = new DirectoryInfo(d);
            try
            {
                foreach (DirectoryInfo d2 in di.GetDirectories())
                {
                    tn2 = new TreeNode(d2.Name, 1, 2);
                    tn.Nodes.Add(tn2);
                    tn2.Nodes.Add("...");
                }
            }
            catch { }

        }

        /// <summary>
        /// Occurs when the mouse pointer is over treeview and a mouse button is pressed.
        /// </summary>
        private void treeView_TreeForBatch_MouseDown(object sender, MouseEventArgs e)
        {
            // Get node selected position from the mouse coordinates
            treeView_TreeForBatch.SelectedNode = treeView_TreeForBatch.GetNodeAt(e.X, e.Y);　

            if (treeView_TreeForBatch.SelectedNode != null)
            {
                nodePathClient = treeView_TreeForBatch.SelectedNode.FullPath;
                nodeNameClient = treeView_TreeForBatch.SelectedNode.Text;

                // Keep folder path that you selected before one.
                string tmpPath = textBox_FolderPath.Text;
                textBox_Message.Clear();

                try
                {
                    getFileItemInDir(nodePathClient);
                }
                catch (Exception)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG115;
                    // Redisplay
                    getFileItemInDir(tmpPath);
                }
            }
        }

        
        /// <summary>
        /// Occurs before the tree node is selected.
        /// Cancels the selection if the non-folder and non-drawer is selected.
        /// </summary>
        private void treeview_TreeForiAD_BeforeSelect(object sender, TreeViewCancelEventArgs e)
        {
            // clear message.
            textBox_Message.Clear();

            // not a new folder
            if (e.Node.Tag != null)
            {
                NodeInfo objNodeInfo = (NodeInfo)e.Node.Tag;

                if (objNodeInfo.Type != "Drawer" && objNodeInfo.Type != "Folder" && objNodeInfo.Type != "NewFolder")
                {
                    // cancels the selection
                    e.Cancel = true;
                    treeview_TreeForiAD.SelectedNode = null;
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG109;
                }
            }
        }

        /// <summary>
        /// Occurs after the tree node is selected.
        /// </summary>
        /// <param name="sender">The object that raised the event.</param>
        /// <param name="e">An TreeViewEventArgs that contains the event data.</param>
        private void treeview_TreeForiAD_AfterSelect(object sender, TreeViewEventArgs e)
        {
            NodeInfo ni = (NodeInfo)e.Node.Tag;
            if (ni != null && ni.Type == "NewFolder")
            {
                treeview_TreeForiAD.LabelEdit = true;
                treeview_TreeForiAD.SelectedNode.BeginEdit();   
            }
        }

        /// <summary>
        /// Occurs when the mouse pointer is over treeview and a mouse button is pressed.
        /// Sets the folder name editing propriety.
        /// </summary>
        private void treeview_TreeForiAD_MouseDown(object sender, MouseEventArgs e)
        {
            treeview_TreeForiAD.LabelEdit = false;

            if (treeview_TreeForiAD.SelectedNode != null)
            {
                NodeInfo ni = (NodeInfo)treeview_TreeForiAD.SelectedNode.Tag;
                if (ni != null && ni.Type == "NewFolder")
                {
                    treeview_TreeForiAD.LabelEdit = true;
                    treeview_TreeForiAD.SelectedNode.BeginEdit();
                }
            }
        }

        /// <summary>
        /// Occurs after the tree node label text is edited.
        /// Input check of the file name.
        /// </summary>
        private void treeview_TreeForiAD_AfterLabelEdit(object sender, NodeLabelEditEventArgs e)
        {
            if (e.Label == null)
            {
                // Consideration of the case that had been registered with the name "New Folder"
                if (Common.IsDuplicateFolderName(e.Node.Parent.Nodes, e.Node.Text))
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG123;
                }

                return;
            }

            if (e.Label.Length == 0)
            {
                e.CancelEdit = true;
                return;
            }

            // Check unavailable characters
            ret = Common.CheckInvalidChars(e.Label);
            if (ret != -1)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG103;
                e.CancelEdit = true;
                return;
            }

            // Check duplicate folder name exists
            if (Common.IsDuplicateFolderName(e.Node.Parent.Nodes, e.Label))
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG123;
                e.CancelEdit = true;
            }
            else
            {
                textBox_Message.Clear();
            }

            e.Node.EndEdit(false);             
        }

        /// <summary>
        /// Provides data for the CellFormatting event of a DataGridView.
        /// When the OCR results are displayed in the view,
        /// change the background color of the cell with a specific value.
        /// If the equivalence of two or more lines followed in TemplateTitle column,
        /// Remove Borders and the value of the second and subsequent rows.
        /// (It looks like has been the previous row and merge.)
        /// </summary>
        private void dataGridView_OCRResult_CellFormatting(object sender, DataGridViewCellFormattingEventArgs e)
        {
            DataGridView dgv = (DataGridView)sender;

            // Check the column of the cell
            if (dgv.Columns[e.ColumnIndex].Name == "Result")
            {
                string val = (string)e.Value;

                // The value of the cell, changes the background color
                if (val == "OK")
                {
                    e.CellStyle.BackColor = Color.LightGreen;
                }
                else if (val == "NG")
                {
                    e.CellStyle.BackColor = Color.OrangeRed;
                    e.CellStyle.ForeColor = Color.White;
                }
                else if (val == "UNMATCH")
                {
                    e.CellStyle.BackColor = Color.Gray;
                }
            }

            // Cell binding
            // if first row, do nothing.
            if (e.RowIndex == 0)
                return;

            if ((dgv.Columns[e.ColumnIndex].Name == "TemplateTitle") && IsTheSameCellValue(e.ColumnIndex, e.RowIndex))
            {
                e.Value = "";
                e.FormattingApplied = true;
            }
        }       

        /// <summary>
        /// Occurs when a cell needs to be drawn.
        /// Merge Cells.
        /// </summary>
        private void dataGridView_OCRResult_CellPainting(object sender, DataGridViewCellPaintingEventArgs e)
        {
            DataGridView dgv = (DataGridView)sender;

            e.AdvancedBorderStyle.Bottom = DataGridViewAdvancedCellBorderStyle.None;

            if (e.RowIndex < 1 || e.ColumnIndex < 0)
                return;

            if ((dgv.Columns[e.ColumnIndex].Name == "TemplateTitle") && IsTheSameCellValue(e.ColumnIndex, e.RowIndex))
            {
                e.AdvancedBorderStyle.Top = DataGridViewAdvancedCellBorderStyle.None;
            }
            else
            {
                e.AdvancedBorderStyle.Top = dgv.AdvancedCellBorderStyle.Top;
            }

        }

        /// <summary>
        /// Occurs when the content within a cell is clicked.
        /// Only performing a subsequent process when the Delete button or Re-OCR button is pressed.
        /// </summary>
        private void dataGridView_OCRResult_CellContentClick(object sender, DataGridViewCellEventArgs e)
        {
            DataGridView dgv = (DataGridView)sender;

            if (dgv.Columns[e.ColumnIndex].Name == "DeleteButton")
            {
                DeleteButton_Click(dgv, e);

            }
            else if (dgv.Columns[e.ColumnIndex].Name == "IndividualOCRRun")
            {
                ReOCRButton_Click(dgv, e);
            }
        }

        /// <summary>
        /// Occurs when the SCAN button is clicked.
        /// Do continuous scanning.
        /// Saves the scanned image to a selected folder.
        /// </summary>
        private void ScanButton_Click(object sender, EventArgs e)
        {
            List<string> retPathList = Common.ExecuteScan(sender, e, 2);

            // If an error occurs during Scan
            if (retPathList.Count == 0)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG201;
                return;
            }

            string selectPath = textBox_FolderPath.Text + @"\";

            ret = Common.CheckDirectoryExistence(selectPath);
            if ( ret != 0)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG116;
                return;                
            }

            // Until the save process is finished, changing the folder is not allowed
            treeView_TreeForBatch.Enabled = false;

            try
            {
                for (int i = 0; i < retPathList.Count; i++)
                {
                    string savePath = selectPath;

                    savePath += Path.GetFileName(retPathList[i]);

                    File.Copy(retPathList[i], savePath);
                }
            }
            catch (Exception)
            {

                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG201;
                treeView_TreeForBatch.Enabled = true;
                return;                
            }

            getFileItemInDir(selectPath);
            treeView_TreeForBatch.Enabled = true;

            textBox_Message.ForeColor = Color.Black;
            
            textBox_Message.Text = Properties.Resources.MSG001;
        }

        /// <summary>
        /// Occurs when the OCR button is clicked.
        /// To image files under the selected folder, it carried a scan.
        /// It runs the OCR process based on the definition in the asynchronous.
        /// Until the OCR process is completed, control of each button and the data grid view is impossible.
        /// </summary>
        private void OCRButton_Click(object sender, EventArgs e)
        {

            bw = new BackgroundWorker();

            // If during the asynchronous processing.
            if (bw.IsBusy)
            {
                return;
            }

            try
            {
                textBox_Message.Clear();

                // Get the path of the file with the extension of the image file in an array.
                string[] arrayImgPath = getFilePathInDir();

                // Initialize list for output to DataGridView.
                ocrResultObj.Clear();

                // If the file can not be acquired
                if (arrayImgPath.Length == 0)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG101;
                    return;
                }

                // initialize the control.
                OCRprogressBar.Minimum = 0;
                OCRprogressBar.Maximum = arrayImgPath.Length;
                OCRprogressBar.Value = 0;

                // create folder for cut-out image.
                saveFolderPath = currentDirPath + @"\temp_image\" + DateTime.Now.ToString("yyyyMMddHHmmss");
                System.IO.Directory.CreateDirectory(saveFolderPath);

                AllButtonInactive();

                bw.DoWork += new DoWorkEventHandler(backgroundWorker1_DoWork);
                bw.RunWorkerCompleted += new RunWorkerCompletedEventHandler(backgroundWorker1_RunWorkerCompleted);
                bw.WorkerReportsProgress = true;
                bw.ProgressChanged += new ProgressChangedEventHandler(backgroundWorker1_ProgressChanged);

                bw.RunWorkerAsync(arrayImgPath);
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG809;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Occurs when RunWorkerAsync is called.
        /// Instance is created at the time of pressing OCR button.
        /// It does OCR processing asynchronously.
        /// The number of files is set in the argument run the OCR.
        /// Do the identification of the title.
        /// It makes a determination and search of OCR results.
        /// </summary>
        private void backgroundWorker1_DoWork(object sender, DoWorkEventArgs e)
        {

            string[] arrayImgPath = (string[])e.Argument;

            String tempName = string.Empty;

            int count = 0;

            try
            {
                foreach (string path in arrayImgPath)
                {
                    Bitmap imageForOcr = new Bitmap(path);
                    List<KeywordsElement> keyElm = null;

                    page = engineE.Process(imageForOcr);
                    ri = page.GetIterator();
                    if (ri.GetText(PageIteratorLevel.TextLine) != null)
                    {
                        // Title identification
                        foreach (DefiniitonElement def in defElmList)
                        {
                            // Get a string of top line.
                            String str = ri.GetText(PageIteratorLevel.TextLine);

                            // If the title is included
                            if (str.Contains(def.id) == true)
                            {
                                // Set a keyword list.
                                tempName = def.id;
                                keyElm = def.Keywords;
                                ri.Dispose();
                                break;
                            }
                        }
                    }

                    // If the title is not contained in the OCR results
                    if (keyElm == null)
                    {
                        // Set unmatched
                        ocrResultObj.Add(new DataGridViewObj(System.IO.Path.GetFileName(path), "UNMATCH", "UNMATCH", "UNMATCH", "UNMATCH", null));
                        if (!ri.IsDisposed)
                        {
                            ri.Dispose();
                        }

                        if (!page.IsDisposed)
                        {
                            page.Dispose();
                        }
                    }
                    else
                    {
                        foreach (KeywordsElement elm in keyElm)
                        {
                            if (ri.IsDisposed)
                            {
                                ri = page.GetIterator();
                            }

                            DataGridViewObj dgvo = TesseractOcr(imageForOcr, System.IO.Path.GetFileName(path), saveFolderPath, elm, tempName);
                            ocrResultObj.Add(dgvo);
                            ri.Dispose();
                        }
                        imageForOcr.Dispose();
                        page.Dispose();
                        System.GC.Collect();
                    }
                    bw.ReportProgress(count++);
                }

            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG804;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Occurs when ReportProgress is called.
        /// Instance is created at the time of pressing OCR button.
        /// It sets ProgressPercentage in asynchronously.
        /// </summary>
        private void backgroundWorker1_ProgressChanged(object sender, ProgressChangedEventArgs e)
        {
            OCRprogressBar.Value = e.ProgressPercentage;
        }

        /// <summary>
        /// Occurs when the background operation has completed, has been canceled, or has raised an exception.
        /// Initializes the datagridview, and displays the OCR results.
        /// Of each control that was impossible to control during the asynchronous processing start return even I do.
        /// </summary>
        private void backgroundWorker1_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
        {
            dataGridView_OCRResult.SuspendLayout();

            dataGridView_OCRResult.Rows.Clear();

            foreach (DataGridViewObj dgobj in ocrResultObj)
            {
                dataGridView_OCRResult.Rows.Add("DELETE", dgobj.templateName, dgobj.fileName, dgobj.result, dgobj.keyword, dgobj.relatedWord, dgobj.relatedImg, "RE-OCR");
            }

            dataGridView_OCRResult.ResumeLayout();

            if (!ri.IsDisposed)
            {
                ri.Dispose();
            }

            if (!page.IsDisposed)
            {
                page.Dispose();
            }

            OCRprogressBar.Value = 0;

            getFileItemInDir(ocrFolderPath);

            var items = listView_FolderPath.Items;

            for (int i = 0; i < items.Count; i++)
            {
                foreach (DataGridViewRow row in dataGridView_OCRResult.Rows)
                {
                    if ((string)row.Cells["FileName"].Value == items[i].Text)
                    {
                        items[i].SubItems.Add((string)row.Cells["TemplateTitle"].Value);
                        break;
                    }
                }
            }

            listView_FolderPath.AutoResizeColumns(ColumnHeaderAutoResizeStyle.ColumnContent);

            AllSelect();

            AllButtonActive();

            textBox_Message.ForeColor = Color.Black;

            textBox_Message.Text = Properties.Resources.MSG002;
        }

        /// <summary>
        /// Occurs when the CREATE FILE button is clicked.
        /// It is once OCR is run on a form, 
        /// and when the image files under the selected folder is present, 
        /// I get the items you need to get the OCR result from the list view in the tab page to the file name.
        /// Then it gets the string attached value to items that fall from the data grid view, 
        /// and the newly generated file that you append a value to the original file.
        /// ※In this development, it is in the wake of the upload request issued to iAD.
        /// </summary>
        private void CreateFileButton_Click(object sender, EventArgs e)
        {
            string saveFolder = string.Empty;

            string savePath = string.Empty;

            textBox_Message.Clear();

            // Get the path of the file that is checked in the list view.
            string[] arraySelectedImagePath = getCheckFilePathInDir();

            // Use the registration completion dialog output
            string[] arraySaveFileName = new string[arraySelectedImagePath.Length];

            try
            {
                if (arraySelectedImagePath.Length == 0 || listView_FolderPath.Items.Count == 0)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG117;
                    return;
                }

                ret = Common.CheckInputTreeNode(treeview_TreeForiAD.SelectedNode);

                // If the folder does not exist
                if (ret != 0)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG110;
                    return;
                }

                saveFolder = treeview_TreeForiAD.SelectedNode.FullPath;

                // input check for DataGridView
                ret = CheckOCRResult();

                // If the data does not exist in the DataGridView.
                if (ret == 1)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG118;
                    return;
                }
                // If the RelationWord does not exist in the DataGridView.
                else if (ret == 2)
                {
                    textBox_Message.ForeColor = Color.Red;
                    textBox_Message.Text = Properties.Resources.MSG119;
                    return;
                }

                // "file name append" check
                foreach (int i in appendCount)
                {
                    if (i >= 1)
                    {
                        DialogResult result = MessageBox.Show(Properties.Resources.MSG705,
                                                    Properties.Resources.TTL101,
                                                    MessageBoxButtons.YesNo,
                                                    MessageBoxIcon.Exclamation);

                        if (result == DialogResult.No)
                        {
                            return;
                        }
                        else if (result == DialogResult.Yes)
                        {
                            break;
                        }
                    }
                }

                bool thumbnailFlag = false;

                for (int i = 0; i < arraySelectedImagePath.Length; i++)
                {
                    ret = Common.CheckFileSize(arraySelectedImagePath[i]);

                    if (ret != 0)
                    {
                        thumbnailFlag = true;

                        Bitmap image = new Bitmap(arraySelectedImagePath[i]);

                        image.SetResolution(100.0F, 100.0F);

                        saveFolderPath = currentDirPath + @"\temp_image\" + DateTime.Now.ToString("yyyyMMddHHmmss");
                        System.IO.Directory.CreateDirectory(saveFolderPath);

                        string tmpFileName = Path.GetFileName(arraySelectedImagePath[i]);
                        string tmpImgPath = saveFolderPath + @"\" + tmpFileName;
                        image.Save(tmpImgPath);

                        ret = Common.CheckFileSize(tmpImgPath);
                        image.Dispose();

                        if (ret != 0)
                        {
                            textBox_Message.ForeColor = Color.Red;
                            textBox_Message.Text = Properties.Resources.MSG105;
                            return;
                        }

                        arraySelectedImagePath[i] = tmpImgPath;
                    }

                }

                if (thumbnailFlag)
                {
                    DialogResult result = MessageBox.Show(Properties.Resources.MSG701,
                                                    Properties.Resources.TTL101,
                                                    MessageBoxButtons.YesNo,
                                                    MessageBoxIcon.Exclamation);

                    if (result == DialogResult.No)
                    {
                        return;
                    }
                }

                AllButtonInactive();

                OCRprogressBar.Minimum = 0;
                OCRprogressBar.Maximum = arraySelectedImagePath.Length;
                OCRprogressBar.Value = 0;
#if _DEBUG_LOCAL
                saveFolder = @"C:\" + saveFolder;
                ret = Common.CheckFileExistence(saveFolder);
                if (ret != 0)
                {
                    System.IO.Directory.CreateDirectory(saveFolder);
                }
#endif

                // Document name list for new registration
                List<string> strNewFileNameList = new List<string>();

                // Document name list for updating registration
                List<string> strUpdateFileNameList = new List<string>();

                // Document ID list for updating registration
                List<string> strUpdateFileIDList = new List<string>();

                // Document path list for new registration
                List<string> strUploadFilePathListNew = new List<string>();

                // Document path list for updating registration
                List<string> strUploadFilePathListUpdate = new List<string>();

                // Attribute CSV path list for new registration
                List<string> strCSVFilePathListNew = new List<string>();

                // Attribute CSV path list for updating registration
                List<string> strCSVFilePathListUpdate = new List<string>();

                for (int i = 0; i < arraySelectedImagePath.Length; i++)
                {
                    OCRprogressBar.Value++;

                    string strNowSearchFileName = Path.GetFileName(arraySelectedImagePath[i]);
                    string tmpFileName = "_" + strNowSearchFileName;
                    DataTable dtData = new DataTable();
                    dtData.Columns.Add("attibuteID", typeof(String));
                    dtData.Columns.Add("attibuteData", typeof(String));

                    foreach (DataGridViewRow row in dataGridView_OCRResult.Rows)
                    {
                        if ((string)row.Cells["FileName"].Value == strNowSearchFileName)
                        {
                            if ((string)row.Cells["Result"].Value != "UNMATCH")
                            {
                                DataRow dr = dtData.NewRow();
                                dr["attibuteID"] = getAttributeID((string)row.Cells["Keyword"].Value);

                                if (row.Cells["RelationWord"].Value == null)
                                {
                                    dr["attibuteData"] = "";    // Empty data
                                }
                                else
                                { 
                                    dr["attibuteData"] = (string)row.Cells["RelationWord"].Value;
                                }

                                dtData.Rows.Add(dr);

                                if (appendItemKey.Contains((string)row.Cells["Keyword"].Value))
                                {
                                    string tmpTextInCell = (string)row.Cells["RelationWord"].Value;

                                    tmpTextInCell = Common.DeleteNewLine(tmpTextInCell);
                                    tmpTextInCell = tmpTextInCell.Trim();

                                    ret = Common.CheckInvalidChars(tmpTextInCell);
                                    if (ret != -1)
                                    {
                                        dataGridView_OCRResult.CurrentCell = row.Cells["RelationWord"];

                                        textBox_Message.ForeColor = Color.Red;

                                        textBox_Message.Text = Properties.Resources.MSG120 + "(" + tmpTextInCell[ret].ToString() + ")";
                                        return;
                                    }

                                    tmpFileName = tmpTextInCell + tmpFileName;
                                }
                                else
                                {
                                    continue;
                                }
                            }

                            // Check for duplicate file names
                            if (arraySaveFileName.Contains(tmpFileName))
                            {
                                textBox_Message.ForeColor = Color.Red;
                                textBox_Message.Text = Properties.Resources.MSG121;
                                return;
                            }

                            arraySaveFileName[i] = tmpFileName;
                            savePath = saveFolder + @"\" + tmpFileName;
                        }
                    }

#if _DEBUG_LOCAL

                    savePath = saveFolder + @"\" + tmpFileName;

                    ret = Common.CheckFileNameLength(savePath);

                    if (ret != 0)
                    {
                        textBox_Message.ForeColor = Color.Red;
                        textBox_Message.Text = Properties.Resources.MSG102;
                        return;
                    }
#endif
                    
                    string csvFilePath = saveAttributeCSV(dtData, tmpFileName);

                    bool updateFlag = false;

                    NodeInfo info = Common.GetDuplicateFile(treeview_TreeForiAD.SelectedNode.Nodes,
                                                            tmpFileName,
                                                            ((NodeInfo)treeview_TreeForiAD.SelectedNode.Tag).Type);
                    if (info != null)
                    {
                        updateFlag = true;

                        //Console.WriteLine("strName: " + strNames[1]);
                        strUpdateFileNameList.Add(tmpFileName);

                        //Console.WriteLine("ID: " + info.Id);
                        strUpdateFileIDList.Add(info.Id);

                        strUploadFilePathListUpdate.Add(arraySelectedImagePath[i]);

                        //Console.WriteLine("csvFilePath: " + csvFilePath);
                        strCSVFilePathListUpdate.Add(csvFilePath);
                    }

                    if (!updateFlag)
                    {
                        //Console.WriteLine("tmpFileName: " + tmpFileName);
                        strNewFileNameList.Add(tmpFileName);

                        strUploadFilePathListNew.Add(arraySelectedImagePath[i]);

                        //Console.WriteLine("csvFilePath: " + csvFilePath);
                        strCSVFilePathListNew.Add(csvFilePath);
                    }

                }

                if (strUploadFilePathListUpdate.Count > 0)
                {
                    DialogResult objDialogResult = MessageBox.Show(Properties.Resources.MSG703,
                                                    Properties.Resources.TTL101,
                                                    MessageBoxButtons.YesNo,
                                                    MessageBoxIcon.Exclamation);
                    if (objDialogResult == DialogResult.No)
                    {                       
                        strUpdateFileNameList = new List<string>();
                        strUploadFilePathListUpdate = new List<string>();
                        strCSVFilePathListUpdate = new List<string>();

                        if (strUploadFilePathListNew.Count == 0)
                        {
                            textBox_Message.ForeColor = Color.Red;
                            textBox_Message.Text = Properties.Resources.MSG122;
                            return;
                        }
                    }
                }

                string strNewFolderName = null;
                string strID = null;
                NodeInfo objNodeInfo = new NodeInfo();

                objNodeInfo = (NodeInfo)treeview_TreeForiAD.SelectedNode.Tag;
                
                if (objNodeInfo.Type == "NewFolder")
                {
                    TreeNode objParentNode = treeview_TreeForiAD.SelectedNode.Parent;
                    NodeInfo objNodeInfoParent = (NodeInfo)objParentNode.Tag;
                    //Console.WriteLine("objNodeInfoParent.Id: " + objNodeInfoParent.Id);
                    //Console.WriteLine("objNodeInfoParent.Name: " + objNodeInfoParent.Name);

                    strID = objNodeInfoParent.Id;

                    string strFullPath = treeview_TreeForiAD.SelectedNode.FullPath;

                    string[] strArrayData = strFullPath.Split('\\');

                    strNewFolderName = strArrayData[strArrayData.Length - 1];
                }
                else
                {
                    strID = objNodeInfo.Id;
                }

#if _DEBUG_LOCAL
                 
                for (int i = 0; i < strUploadFilePathListUpdate.Count; i++)
                {
                    savePath = System.IO.Path.GetDirectoryName(savePath) + @"\" + strUpdateFileNameList[i];
                    Common.SaveImageFile(strUploadFilePathListUpdate[i], savePath);
                }

                for (int i = 0; i < strUploadFilePathListNew.Count; i++)
                {
                    savePath = System.IO.Path.GetDirectoryName(savePath) + @"\" + strNewFileNameList[i];
                    Common.SaveImageFile(strUploadFilePathListNew[i], savePath);
                }

                ret = 0;

#else
                ret = Common.RegDocumentFTP(strID,                       // object ID
                                            strNewFolderName,            // Folder name for new create
                                            strNewFileNameList,          // Document name list for new registration
                                            strUpdateFileNameList,       // Document name list for updating registration
                                            strUpdateFileIDList,         // Document ID list for updating registration
                                            strUploadFilePathListNew,    // Document path list for new registration
                                            strUploadFilePathListUpdate, // Document path list for updating registration
                                            strCSVFilePathListNew,       // Attribute CSV path list for new registration
                                            strCSVFilePathListUpdate);   // Attribute CSV path list for updating registration
#endif
                if (ret == 0)
                {
                    saveFolder = treeview_TreeForiAD.SelectedNode.FullPath;

                    Common.GetDocuments(treeview_TreeForiAD);

                    treeview_TreeForiAD.Nodes[0].EnsureVisible();
                }

                string strUploadComplete = string.Empty;
                strUploadComplete = "Save Folder:\r\n" + saveFolder + "\\\r\n\r\nSave Files:";
                foreach (string str in strNewFileNameList)
                {
                    strUploadComplete += "\r\n" + str;
                }
                foreach (string str in strUpdateFileNameList)
                {
                    strUploadComplete += "\r\n" + str;
                }

                MessageBox.Show(strUploadComplete,
                            Properties.Resources.TTL001,
                                MessageBoxButtons.OK,
                                MessageBoxIcon.Information);

                textBox_Message.ForeColor = Color.Black;

                textBox_Message.Text = Properties.Resources.MSG003;
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG816;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
            finally
            {
                AllButtonActive();
                OCRprogressBar.Value = 0;
            }
        }

        /// <summary>
        /// Occurs when the Individual OCR button is clicked.
        /// Launch the form for IndividualOCR in Modal
        /// </summary>
        private void IndividualOCRButton_Click(object sender, EventArgs e)
        {
            Form modalDialog = new IndividualOCR();
            this.Visible = false;
            DialogResult result = modalDialog.ShowDialog();
            this.Visible = true;
            this.Activate();

        }

        /// <summary>
        /// Occurs when the Exit button is clicked.
        /// Quits the application.
        /// </summary>
        private void ExitButton_Click(object sender, EventArgs e)
        {
            this.Close();
        }

        /// <summary>
        /// Occurs when the SELECT ALL button is clicked.
        /// Call the whole selection process.
        /// </summary>
        private void SelectAllButton_Click(object sender, EventArgs e)
        {
            AllSelect();
        }

        /// <summary>
        /// Occurs when the DESELECT ALL button is clicked.
        /// Totally deselect the list view.
        /// </summary>
        private void DeselectAllButton_Click(object sender, EventArgs e)
        {
            foreach (System.Windows.Forms.ListViewItem item in this.listView_FolderPath.Items)
            {
                item.Checked = false;
            }
        }

        #endregion Event

        /// <summary>
        /// It is called from the asynchronous processing, run the OCR recognition for the specified image.
        /// Verification of the actual OCR and OCR results are performed by another method,
        /// Here determines whether the result is obtained that meets the content defined.
        /// Results Depending on the presence or absence of, 
        /// and controls the contents of the return value (object to be displayed in the data grid view).
        /// </summary>
        /// <param name="tesBmp">OCR target image(Bitmap type)</param>
        /// <param name="fileName">The file name of the OCR target</param>
        /// <param name="path">Save path of the file to be created for display</param>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <param name="tempName">Form ID(The name of the form definition)</param>
        /// <returns>Object of DataGridViewObj type)</returns>
        private DataGridViewObj TesseractOcr(Bitmap tesBmp, string fileName, string path, KeywordsElement elm, string tempName)
        {
            DataGridViewObj dObj = new DataGridViewObj(string.Empty, string.Empty, string.Empty, string.Empty, string.Empty, null);
            OcrByTessResultObj obj = new OcrByTessResultObj(string.Empty, string.Empty, string.Empty, Rectangle.Empty);

            obj = ExtractWordsByTesseract(elm);

            if (obj.result == "OK")
            {
                Bitmap bmpOrg = new Bitmap(tesBmp);
                Bitmap bmpNew = bmpOrg.Clone(obj.rectCutArea, bmpOrg.PixelFormat);

                string imgPath = path + @"\" + DateTime.Now.ToString("yyyyMMddHHmmssfff") + ".tif";
                bmpNew.Save(imgPath, System.Drawing.Imaging.ImageFormat.Tiff);

                System.IO.FileStream fs = new System.IO.FileStream(imgPath, System.IO.FileMode.Open, FileAccess.Read);

                Image imgNew = Image.FromStream(fs);
                fs.Close();

                dObj = new DataGridViewObj(fileName, tempName, obj.result, obj.keyword, obj.relatedWord, imgNew);

                bmpNew.Dispose();
                bmpOrg.Dispose();
                System.GC.Collect();
            }
            else
            {
                dObj = new DataGridViewObj(fileName, tempName, obj.result, obj.keyword, obj.relatedWord, null);
            }

            return dObj;
        }

        /// <summary>
        /// It is called from the asynchronous processing, and analyze the results of the OCR recognition, 
        /// and extracts an OCR recognition result based on configured rules in the definition file.
        /// In the return to OcrByTessResultObj, the search results OK / NG, search keyword, 
        /// a result of the link and keywords, and stores the coordinates.
        /// </summary>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <returns>Object of OcrByTessResultObj type</returns>
        private OcrByTessResultObj ExtractWordsByTesseract(KeywordsElement elm)
        {
            string word = string.Empty;
            string ocrResult = string.Empty;
            Rect keyBounds = Rect.Empty;
            
            ExtractResultObj erobj = new ExtractResultObj(string.Empty, Rectangle.Empty);
            string trimRelatedWord = string.Empty;
            bool hitFlg = false;


            if (elm.ocrMode == "Word")
            {
                level = PageIteratorLevel.Word;
            }
            else
            {
                level = PageIteratorLevel.TextLine;
            }

            if (ri == null)
            {
                OcrByTessResultObj objNG2 = new OcrByTessResultObj("NG", elm.searchWord, "", Rectangle.Empty);
                return objNG2;
            }
              
            do
            {
                word = ri.GetText(level);

                if (word == null)
                {
                    continue;
                }
                if (word.Contains(elm.searchWord))
                {
                    hitFlg = true;

                    ri.TryGetBoundingBox(level, out keyBounds);

                    
                    if (level == PageIteratorLevel.Word)
                    {
                        erobj = ExtractWordUnit(elm, keyBounds);
                    }
                    else if (level == PageIteratorLevel.TextLine)
                    {
                        erobj = ExtractTextLineUnit(elm, keyBounds);
                    }

                    // Delete the line break.
                    trimRelatedWord = Common.DeleteNewLine(erobj.resultStr);

                    if (trimRelatedWord.Length > 0)
                    {
                        ocrResult = "OK";
                    }
                    else
                    {
                        ocrResult = "NG";
                    }

                    break;
                }

            } while (ri.Next(level));
            
            if (hitFlg)
            {
                if (trimRelatedWord.Length > 0 && erobj.resultRect != Rectangle.Empty)
                {
                    OcrByTessResultObj objOK = new OcrByTessResultObj(ocrResult, elm.searchWord, erobj.resultStr, erobj.resultRect);
                    return objOK;
                }
                else
                {
                    OcrByTessResultObj objNG = new OcrByTessResultObj("No hit", elm.searchWord, "", Rectangle.Empty);
                    return objNG;
                }
            }

            OcrByTessResultObj objNG1 = new OcrByTessResultObj("NG", elm.searchWord, "", Rectangle.Empty);
            return objNG1;
        }

        /// <summary>
        /// We analyze the results of OCR recognition by word, 
        /// and extracting relevant character string based on the OCR range set in the definition file.
        /// </summary>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <param name="keyBounds">Coordinate information of the keyword</param>
        /// <returns>Related string</returns>
        private ExtractResultObj ExtractWordUnit(KeywordsElement elm, Rect keyBounds)
        {

            ResultIterator tmpRi = ri;
            Rect rectBounds = Rect.Empty;
            string relatedWord = string.Empty;
            
            ExtractResultObj erobj = new ExtractResultObj(string.Empty, Rectangle.Empty);
            int x1 = int.MaxValue;
            int y1 = int.MaxValue;
            int x2 = 0;
            int y2 = 0;

            do
            {
                relatedWord = tmpRi.GetText(level);
                
                tmpRi.TryGetBoundingBox(level, out rectBounds);
                
                Rect relatedRectBounds = new Rect(keyBounds.X1 + elm.startPointX, keyBounds.Y1 + elm.startPointY, elm.rangeWidth, elm.rangeHeight);
                
                if (relatedRectBounds.X1 <= rectBounds.X1 &&
                    relatedRectBounds.Y1 <= rectBounds.Y1 &&
                    relatedRectBounds.X2 >= rectBounds.X2 &&
                    relatedRectBounds.Y2 >= rectBounds.Y2)
                {   
                    ret = Common.CheckInputStr(erobj.resultStr);
                    if (ret == 0)
                    {
                        erobj.resultStr += " ";
                    }

                    erobj.resultStr += relatedWord;

                    x1 = Math.Min(x1, rectBounds.X1);
                    y1 = Math.Min(y1, rectBounds.Y1);
                    x2 = Math.Max(x2, rectBounds.X2);
                    y2 = Math.Max(y2, rectBounds.Y2);

                    erobj.SetRect(x1, y1, x2 - x1, y2 - y1);
                }

                relatedRectBounds = Rect.Empty;

            } while (tmpRi.Next(level));

            return erobj;
        }

        /// <summary>
        /// We analyze the results of OCR recognition by TextLine, 
        /// and extracting relevant character string based on the OCR range set in the definition file.
        /// </summary>
        /// <param name="elm">Objects generated an OCR definition file based</param>
        /// <param name="keyBounds">Coordinate information of the keyword</param>
        /// <returns>Related string</returns>
        private ExtractResultObj ExtractTextLineUnit(KeywordsElement elm, Rect keyBounds)
        {
            Rect textLineRectBounds = Rect.Empty;
            ResultIterator tmpRi = ri;
            string[] keys = elm.searchWord.Split(' ');

            ExtractResultObj erobj = new ExtractResultObj(string.Empty, Rectangle.Empty);
            int x1 = int.MaxValue;
            int y1 = int.MaxValue;
            int x2 = 0;
            int y2 = 0;

            Rect relatedRectBounds = new Rect(keyBounds.X1 + elm.startPointX, keyBounds.Y1 + elm.startPointY, elm.rangeWidth, elm.rangeHeight);

            do
            {
                tmpRi.TryGetBoundingBox(level, out textLineRectBounds);

                if (relatedRectBounds.Y2 < textLineRectBounds.Y1)
                {
                    break;
                }
                
                else if (relatedRectBounds.Y1 <= textLineRectBounds.Y1 && relatedRectBounds.Height >= textLineRectBounds.Height)
                {
                    String textLineStr = string.Empty;

                    do
                    {
                        string wordStr = string.Empty;
                        Rect wordRectBounds = Rect.Empty;
                        
                        wordStr = tmpRi.GetText(PageIteratorLevel.Word);
                        
                        if (!(keys.Contains(wordStr)))
                        {
                            ret = Common.CheckInputStr(textLineStr);
                            if (ret == 0)
                            {
                                textLineStr += " ";
                            }

                            textLineStr += wordStr;
                            
                            tmpRi.TryGetBoundingBox(PageIteratorLevel.Word, out wordRectBounds);

                            x1 = Math.Min(x1, wordRectBounds.X1);
                            y1 = Math.Min(y1, wordRectBounds.Y1);
                            x2 = Math.Max(x2, wordRectBounds.X2);
                            y2 = Math.Max(y2, wordRectBounds.Y2);

                            erobj.SetRect(x1, y1, x2 - x1, y2 - y1);
                        }
                    } while (tmpRi.Next(level, PageIteratorLevel.Word));

                    // Multi-line support
                    ret = Common.CheckInputStr(erobj.resultStr);
                    if (ret == 0)
                    {
                        erobj.resultStr += "\r\n";
                    }
                    erobj.resultStr += textLineStr;
                }

            } while (tmpRi.Next(level));

            return erobj;
        }

        /// <summary>
        /// Enclose a string in double quotes
        /// </summary>
        /// <param name="field"></param>
        /// <returns></returns>
        private string encloseDoubleQuotes(string field)
        {
            if (field.IndexOf('"') > -1)
            {
                field = field.Replace("\"", "\"\"");
            }
            return "\"" + field + "\"";
        }

        /// <summary>
        /// Create a CSV file for the attribute
        /// </summary>
        /// <param name="dtData"></param>
        /// <param name="filename"></param>
        /// <returns></returns>
        private string saveAttributeCSV(DataTable dtData, string filename)
        {
            string sTempFilePath = Path.GetTempFileName();
            //Console.WriteLine("sTempFilePath: " + sTempFilePath);

            using (StreamWriter sw = new StreamWriter(sTempFilePath, false, Encoding.GetEncoding("Shift-JIS")))
            {
                for (int iRow = 0; iRow < dtData.Rows.Count; iRow++)
                {
                    string sRecord = "";

                    // 1 record creation
                    for (int iCol = 0; iCol < dtData.Columns.Count; iCol++)
                    {
                        string field = encloseDoubleQuotes((string)dtData.Rows[iRow][iCol]);

                        // Line breaks are replaced by a string
                        field = field.Replace("\r\n", "--CRLF--");
                        sRecord += string.Format("{0},", field);
                    }

                    // Remove the end of the line of comma
                    sRecord = sRecord.Remove(sRecord.Length - 1, 1);

                    sw.WriteLine(sRecord);
                }

                for (int iRow = 0; iRow < dtDeletedData.Rows.Count; iRow++)
                {
                    string sRecord = "";

                    for (int iCol = 0; iCol < dtDeletedData.Columns.Count; iCol++)
                    {
                        string field = encloseDoubleQuotes((string)dtDeletedData.Rows[iRow][iCol]);

                        sRecord += string.Format("{0},", field);
                    }

                    // Remove the end of the line of comma
                    sRecord = sRecord.Remove(sRecord.Length - 1, 1);

                    sw.WriteLine(sRecord);
                }

                sw.Close();
            }

            string strCSVFilePath = Path.GetDirectoryName(sTempFilePath) + "\\" + Path.GetFileNameWithoutExtension(filename) + ".csv";
            //Console.WriteLine("strCSVFilePath" + strCSVFilePath);

            File.Copy(sTempFilePath, strCSVFilePath, true);

            return strCSVFilePath;
        }

        /// <summary>
        /// gets the attribute ID
        /// </summary>
        /// <param name="strKeyword"></param>
        /// <returns></returns>
        private string getAttributeID(string strKeyword)
        {
            string strAttributeID = null;

            //Console.WriteLine("getAttributeID() START");

            foreach (DefiniitonElement def in defElmList)
            {
                foreach (KeywordsElement keyElm in def.Keywords)
                {
                    string strkeyElmSearchWord = keyElm.searchWord;

                    if (strKeyword == strkeyElmSearchWord)
                    {
                        strAttributeID = keyElm.attributeID;
                        break;
                    }
                }

                if (strAttributeID != null) break;
            }

            //Console.WriteLine("strAttributeID: " + strAttributeID);
            //Console.WriteLine("getAttributeID() END");

            return strAttributeID;
        }

        /// <summary>
        /// Input check of the datagridview.
        /// <returns>Check result</returns>
        /// </summary>
        private int CheckOCRResult()
        {
            
            if (dataGridView_OCRResult.Rows.Count == 0)
            {   
                return 1;
            }

            string relationWord = string.Empty;

            foreach (DataGridViewRow row in dataGridView_OCRResult.Rows)
            {
                if (appendItemKey.Contains((string)row.Cells["KeyWord"].Value))
                {
                    relationWord = (string)row.Cells["RelationWord"].Value;

                    if (relationWord == null)
                    {
                        return 2;
                    }

                    ret = Common.CheckInputStr(relationWord);

                    if (ret != 0)
                    {
                        return 2;
                    }
                }
            }

            return 0;
        }

        /// <summary>
        /// Select all of the ListViewItem.
        /// </summary>
        private void AllSelect()
        {
            foreach (System.Windows.Forms.ListViewItem item in this.listView_FolderPath.Items)
            {
                item.Checked = true;
            }
        }

        /// <summary>
        /// Occurs when the Delete button in DataGridView is clicked.
        /// It displays the delete confirmation message to delete the selected row if there is no problem.
        /// </summary>
        private void DeleteButton_Click(DataGridView sender, DataGridViewCellEventArgs e)
        {
            textBox_Message.Clear();

            if (e.RowIndex > -1)
            {
                DialogResult drRet = MessageBox.Show(Properties.Resources.MSG704,
                                                Properties.Resources.TTL101,
                                                MessageBoxButtons.YesNo,
                                                MessageBoxIcon.Exclamation);
                if (drRet == DialogResult.Yes)
                {
                    DataRow dr = dtDeletedData.NewRow();
                    dr["attibuteID"] = getAttributeID((string)dataGridView_OCRResult.Rows[e.RowIndex].Cells["Keyword"].Value);
                    dr["attibuteData"] = "";
                    dtDeletedData.Rows.Add(dr);

                    dataGridView_OCRResult.Rows.RemoveAt(e.RowIndex);
                }
            }
        }

        /// <summary>
        /// Occurs when the OCR button in DataGridView is clicked.
        /// Show RE-OCR(OCRWindow) screen.
        /// </summary>
        private void ReOCRButton_Click(DataGridView sender, DataGridViewCellEventArgs e)
        {
            textBox_Message.Clear();

            try
            {
                if (e.RowIndex > -1)
                {
                    string argPath = ocrFolderPath + @"\" + sender.CurrentRow.Cells[2].Value;

                    ret = Common.CheckFileExistence(argPath);

                    if (ret != 0)
                    {
                        textBox_Message.ForeColor = Color.Red;
                        textBox_Message.Text = Properties.Resources.MSG101;
                        return;
                    }

                    Bitmap bmp = new Bitmap(argPath);

                    ret = Common.CheckDpiAndSize(bmp);

                    if (ret != 0)
                    {
                        textBox_Message.ForeColor = Color.Red;
                        textBox_Message.Text = Properties.Resources.MSG105;
                        return;
                    }

                    bmp.Dispose();

                    string receiveText = OCRWindow.ShowMiniForm(argPath);

                    if (receiveText != string.Empty && receiveText != null)
                    {
                        sender.CurrentRow.Cells["RelationWord"].Value = receiveText;
                    }
                }
            }
            catch (OutOfMemoryException ex)
            {                
                string message = Properties.Resources.MSG803;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG818;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Sets the inactive to all button/DataGridView/ListView.
        /// </summary>
        private void AllButtonInactive()
        {
            ScanButton.Enabled = false;
            OCRButton.Enabled = false;
            CreateFileButton.Enabled = false;
            IndividualOCRButton.Enabled = false;
            ExitButton.Enabled = false;
            SelectAllButton.Enabled = false;
            DeselectAllButton.Enabled = false;
            dataGridView_OCRResult.Enabled = false;
            listView_FolderPath.Enabled = false;
        }

        /// <summary>
        /// Sets the active to all button/DataGridView/ListView.
        /// </summary>
        private void AllButtonActive()
        {
            ScanButton.Enabled = true;
            OCRButton.Enabled = true;
            CreateFileButton.Enabled = true;
            IndividualOCRButton.Enabled = true;
            ExitButton.Enabled = true;
            SelectAllButton.Enabled = true;
            DeselectAllButton.Enabled = true;
            dataGridView_OCRResult.Enabled = true;
            listView_FolderPath.Enabled = true;
        }

        /// <summary>
        /// Returns the names of files (including their paths) in the specified directory.
        /// List of the acquired file is set to the member variable.
        /// Displays the folder path in the text box.
        /// To add a file name that you get in the list view.
        /// </summary>
        /// <param name="path">directory path</param>
        private void getFileItemInDir(string path)
        {
            ret = Common.CheckDirectoryExistence(path);

            if (ret != 0)
            {
                textBox_Message.ForeColor = Color.Red;
                textBox_Message.Text = Properties.Resources.MSG116;
                return;
            }

            listView_FolderPath.Items.Clear();

            string[] files = System.IO.Directory.GetFiles(path);

            List<string> strList = new List<string>();

            for (int i = 0; i < files.Length; i++)
            {
                if (System.IO.Path.GetExtension(files[i]) == ".png" ||
                    System.IO.Path.GetExtension(files[i]) == ".gif" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpg" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpeg" ||
                    System.IO.Path.GetExtension(files[i]) == ".bmp" ||
                    System.IO.Path.GetExtension(files[i]) == ".dib" ||
                    System.IO.Path.GetExtension(files[i]) == ".tif" ||
                    System.IO.Path.GetExtension(files[i]) == ".tiff" )
                {
                    strList.Add(System.IO.Path.GetFileName(files[i]));
                }
            }

            textBox_FolderPath.Text = path;

            foreach (string s in strList)
            {
                listView_FolderPath.Items.Add(s);
            }

            listView_FolderPath.AutoResizeColumns(ColumnHeaderAutoResizeStyle.ColumnContent);
        }

        /// <summary>
        /// Based on the folder path that is displayed in the text box,
        /// Get the path of the file with the specified extension under the folder.
        /// and it returns the obtained file path as an array of type string.
        /// </summary>
        /// <returns>Image file path array of choice in under the folder</returns>
        private string[] getFilePathInDir()
        {
            ocrFolderPath = textBox_FolderPath.Text + @"\";
            string[] files = System.IO.Directory.GetFiles(textBox_FolderPath.Text);
            List<string> strList = new List<string>();

            for (int i = 0; i < files.Length; i++)
            {
                if (System.IO.Path.GetExtension(files[i]) == ".png" ||
                    System.IO.Path.GetExtension(files[i]) == ".gif" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpg" ||
                    System.IO.Path.GetExtension(files[i]) == ".jpeg" ||
                    System.IO.Path.GetExtension(files[i]) == ".bmp" ||
                    System.IO.Path.GetExtension(files[i]) == ".dib" ||
                    System.IO.Path.GetExtension(files[i]) == ".tif" ||
                    System.IO.Path.GetExtension(files[i]) == ".tiff")
                {
                    strList.Add(System.IO.Path.GetFullPath(files[i]));
                }
            }
            return strList.ToArray();
        }

        /// <summary>
        /// Get the path of the file that is checked in the list view.
        /// and it returns the obtained file path as an array of type string.
        /// </summary>
        /// <returns>Image file path array of choice in under the folder</returns>
        private string[] getCheckFilePathInDir()
        {
            string fullpath;
            List<string> strCheckList = new List<string>();

            foreach (ListViewItem item in listView_FolderPath.Items)
            {
                if (item.Checked)
                {
                    fullpath = string.Empty;
                    fullpath = textBox_FolderPath.Text + @"\" + item.Text;
                    strCheckList.Add(fullpath);
                }
            }
            return strCheckList.ToArray();
        }

        /// <summary>
        /// Change the window size.
        /// </summary>
        private void SetWindowSize()
        {
            int h, w;

            // The height of the display
            h = System.Windows.Forms.Screen.GetBounds(this).Height;
            // The width of the display
            w = System.Windows.Forms.Screen.GetBounds(this).Width;

            if (this.Width > w)
            {
                this.Width = Screen.GetBounds(this).Width - 50;
            }

            if (this.Height > h)
            {
                this.Height = Screen.GetBounds(this).Height - 50;
            }
        }

        /// <summary>
        /// Initialize the DataGridView.
        /// </summary>
        private void InitDataGridView()
        {

            // The row heights adjust to fit the contents of all cells in the rows, including header cells. 
            dataGridView_OCRResult.AutoSizeRowsMode = DataGridViewAutoSizeRowsMode.AllCells;

            dataGridView_OCRResult.Columns["RelationWord"].DefaultCellStyle.WrapMode =
                DataGridViewTriState.True;

            dataGridView_OCRResult.Columns["RelationImage"].DefaultCellStyle.Alignment =
                DataGridViewContentAlignment.MiddleLeft;
        }

        /// <summary>
        /// Initialize the TabControl.
        /// </summary>
        private void InitTabControl()
        {
            tabControl_OCRDefinition.TabPages.Clear();

            foreach (DefiniitonElement def in defElmList)
            {
                int tmpAppendCount = 0;

                TabPage tp = new TabPage(def.id);
                tp.AutoScroll = true;

                ListView lv = new ListView();
                lv.View = View.Details;
                lv.Name = def.id;
                lv.GridLines = true;
                lv.Scrollable = true;

                tp.Controls.Add(lv);
                tabControl_OCRDefinition.TabPages.Add(tp);

                lv.Height = tabControl_OCRDefinition.Height;
                lv.Width = tabControl_OCRDefinition.Width;

                lv.Columns.Add("KeyWord");
                lv.Columns.Add("Append");
                lv.Columns.Add("Mode");

                foreach (KeywordsElement keyElm in def.Keywords)
                {
                    ListViewItem items = new ListViewItem();
                    items.Text = keyElm.searchWord;

                    // "append flag" is true
                    if (keyElm.apndFlg)
                    {
                        tmpAppendCount++;

                        if (tmpAppendCount <= 1)
                        {
                            // Saves the keyword.
                            appendItemKey.Add(keyElm.searchWord);
                        }
                    }

                    items.SubItems.Add(keyElm.apndFlg.ToString());
                    items.SubItems.Add(keyElm.ocrMode);

                    lv.Items.Add(items);
                }

                appendCount.Add(tmpAppendCount);
            }
        }

        /// <summary>
        /// Read the OCR definition file.
        /// </summary>
        private void GetOCRDefinitions()
        {
            try
            {
                System.IO.FileStream fs = new System.IO.FileStream(@strDefPath, System.IO.FileMode.Open);

                System.Xml.Serialization.XmlSerializer serializer = new System.Xml.Serialization.XmlSerializer(typeof(Definiitons));

                Definiitons definitions = (Definiitons)serializer.Deserialize(fs);

                foreach (DefiniitonElement titleElm in definitions.Titles)
                {
                    defElmList.Add(titleElm);
                }

                fs.Close();
            }
            catch (Exception ex)
            {
                string message = Properties.Resources.MSG808;
                m_objLogger.Error(message, ex);
                MessageBox.Show(message + "\r\n" + Properties.Resources.CMMMSG001,
                            Properties.Resources.TTL201,
                            MessageBoxButtons.OK,
                            MessageBoxIcon.Error);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Initialize the TreeView(treeView_TreeForBatch).
        /// </summary>
        private void treeView_TreeForBatch_InitTree()
        {
            ManagementObject mo = new ManagementObject();

            string[] drives = Environment.GetLogicalDrives();
            foreach (string drive in drives)
            {
                // Get the type of drive
                mo.Path = new ManagementPath("Win32_LogicalDisk='" + drive.TrimEnd('\\') + "'");
                int drivetype = Convert.ToInt32(mo.Properties["DriveType"].Value);

                TreeNode node = new TreeNode();
                switch (drivetype)
                {
                    case 0:
                        // Unable to determine drive
                        continue;
                    case 1:
                        // Root directory does not exist on the drive
                        continue;
                    case 2:
                        // Floppy
                        node = new TreeNode(drive, 4, 4);
                        break;
                    case 3:
                    case 6:
                        // HardDisk
                        node = new TreeNode(drive, 0, 0);
                        break;
                    case 4:
                        // Network
                        node = new TreeNode(drive, 5, 5);
                        break;
                    case 5:
                        // CD-ROM
                        node = new TreeNode(drive, 3, 3);
                        break;
                }

                treeView_TreeForBatch.Nodes.Add(node);

                node.Nodes.Add("dummy");
            }
        }

        /// <summary>
        /// Compare the value of the cell as a string.
        /// </summary>
        bool IsTheSameCellValue(int column, int row)
        {

            DataGridViewCell cell1 = dataGridView_OCRResult[column, row];
            DataGridViewCell cell2 = dataGridView_OCRResult[column, row - 1];

            if (cell1.Value == null || cell2.Value == null)
            {
                return false;
            }

            if (cell1.Value.ToString() == cell2.Value.ToString())
            {
                return true;
            }
            else
            {
                return false;
            }
        }

        private void cbo_Language_SelectedIndexChanged(object sender, EventArgs e)
        {

        }

    } // class BatchOCR

    #region For display of DataGridView

    /// <summary>
    /// For display of DataGridView
    /// </summary>
    public class DataGridViewObj
    {
        // OCR file name
        public string fileName = string.Empty;
        // template name
        public string templateName = string.Empty;
        // Result of keyword search(OK/NG)
        public string result = string.Empty;
        // key word
        public string keyword = string.Empty;
        // relation word
        public string relatedWord = string.Empty;
        // cut-out image
        public Image relatedImg = null;

        /// <summary>
        /// DataGridViewObj constructor
        /// </summary>
        public DataGridViewObj(string name, string template, string ocrResult, string key, string relation, Image img)
        {
            fileName = name;
            templateName = template;
            result = ocrResult;
            keyword = key;
            relatedWord = relation;
            relatedImg = img;
        }
    }

    #endregion For display of DataGridView

    #region Object that contains the OCR result

    /// <summary>
    /// Object that contains the OCR result
    /// </summary>
    public class OcrByTessResultObj
    {
        // Result of keyword search(OK/NG)
        public string result = string.Empty;
        // keyword
        public string keyword = string.Empty;
        // relation word
        public string relatedWord = string.Empty;
        // Coordinates attached string to OCR result
        public Rectangle rectCutArea = Rectangle.Empty;

        /// <summary>
        /// OcrByTessResultObj constructor
        /// </summary>
        public OcrByTessResultObj(string ocrResult, string key,string relation, Rectangle rect)
        {
            result = ocrResult;
            keyword = key;
            relatedWord = relation;
            rectCutArea = rect;
        }
    }

    #endregion Object that contains the OCR result

    #region Object that contains the extraction results

    /// <summary>
    /// Object that contains the extraction results
    /// </summary>
    public class ExtractResultObj
    {
        public string resultStr = string.Empty;
        public Rectangle resultRect = Rectangle.Empty;

        /// <summary>
        /// ExtractResultObj constructor
        /// </summary>
        public ExtractResultObj(string str, Rectangle rect)
        {
            resultStr = str;
            resultRect = rect;
        }
        public void SetRect(int x, int y, int width, int height)
        {
            resultRect.X = x;
            resultRect.Y = y;
            resultRect.Width = width;
            resultRect.Height = height;
        }
    }

    #endregion Object that contains the extraction results

    #region Element of OCR definition XML file

    /// <summary>
    /// Root element of OCR definition XML file
    /// </summary>
    [System.Xml.Serialization.XmlRoot("definitions")]
    public class Definiitons
    {
        /// <summary>
        /// Form definition
        /// </summary>
        [System.Xml.Serialization.XmlElement("title")]
        public System.Collections.Generic.List<imgDispAndRecog.DefiniitonElement> Titles { get; set; }
    }

    /// <summary>
    /// Element of OCR definition XML file(It is created for each form definition)
    /// </summary>
    public class DefiniitonElement
    {
        /// <summary>
        /// Elements of each form definition
        /// ID
        /// </summary>
        [System.Xml.Serialization.XmlAttribute("id")]
        public String id { get; set; }

        /// <summary>
        /// Elements of each form definition
        /// keyword
        /// </summary>
        [System.Xml.Serialization.XmlElement("keyword")]
        public System.Collections.Generic.List<imgDispAndRecog.KeywordsElement> Keywords { get; set; }
    }

    /// <summary>
    /// Element of OCR definition XML file(It is created for each one item in the form definition)
    /// </summary>
    public class KeywordsElement
    {
        /// <summary>
        /// keyword id
        /// </summary>
        [System.Xml.Serialization.XmlAttribute("id")]
        public String id { get; set; }
        
        /// <summary>
        /// search word
        /// </summary>
        [System.Xml.Serialization.XmlElement("searchWord")]
        public String searchWord { get; set; }

        /// <summary>
        /// attribute ID
        /// </summary>
        [System.Xml.Serialization.XmlElement("attributeID")]
        public String attributeID { get; set; }

        /// <summary>
        /// Additional necessity to file name
        /// </summary>
        [System.Xml.Serialization.XmlElement("append")]
        public Boolean apndFlg { get; set; }

        /// <summary>
        /// OCR Mode
        /// </summary>
        [System.Xml.Serialization.XmlElement("ocrMode")]
        public String ocrMode { get; set; }

        /// <summary>
        /// Location of the relevant string.
        /// The x-coordinate of the top-left corner of the rectangle.
        /// The y-coordinate of the top-left corner of the rectangle.
        /// </summary>
        [System.Xml.Serialization.XmlElement("startPointX")]
        public int startPointX { get; set; }

        [System.Xml.Serialization.XmlElement("startPointY")]
        public int startPointY { get; set; }

        /// <summary>
        /// Location of the relevant string.
        /// The width of the rectangle.
        /// The height of the rectangle.
        /// </summary>
        [System.Xml.Serialization.XmlElement("Width")]
        public ushort rangeWidth { get; set; }

        [System.Xml.Serialization.XmlElement("Height")]
        public ushort rangeHeight { get; set; }
    }

    #endregion Element of OCR definition XML file
}sds
Element of OCR definition XML file
}
