'''python
class ReportScreen(QMainWindow, PathConfig.UI.FROM_REPORTSCREEN):
    def __init__(self, parent=None):
        super(ReportScreen, self).__init__(parent)
        self.setupUi(self)
        UiComponents.ReportScreenUiComponents(self)
        self.setWindowFlag(Qt.FramelessWindowHint)
        pixmap = QPixmap(PathConfig.IMG.IMAGE_REPORT)
        self.lblbgReport.setPixmap(pixmap.scaled(1024, 600))
        self.btnBackHome.clicked.connect(self.on_click_backhome)
        self.bntMonthly.clicked.connect(self.on_click_MonthlyReport)
        self.btnDaily.clicked.connect(self.on_click_DailyReport)
        self.cmbProduct.activated[str].connect(self.onProductChanges)
        self.chkShiftDetail.stateChanged.connect(self.on_Chk_ShiftEnabled)
        self.fromdate.dateChanged.connect(self.onFromDateChanged)
        self.todate.dateChanged.connect(self.onToDateChanged)
        self.cmbShiftId.currentTextChanged.connect(self.on_change_ShiftId)
        self.btnView.clicked.connect(self.on_click_ok)
        self.btnExport.clicked.connect(self.on_click_exportCsv)

        # Variable Declarations
        self.flgdaily = False
        self.flgMonthly = False
        self.flgShiftDetail = False
        time = QDateTime.currentDateTime()
        self.fromdate.setDateTime(QDateTime.currentDateTime())
        self.fromdate.setDisplayFormat("dd/MM/yyyy")
        self.selectedvalue = self.fromdate.dateTime()
        self.selectedfromdate = self.selectedvalue.toString("dd-MM-yyyy")  # get date from QDateEdit
        self.todate.setDateTime(QDateTime.currentDateTime())
        self.todate.setDisplayFormat("dd/MM/yyyy")
        self.selectedtovalue = self.fromdate.dateTime()
        self.selectedtodate = self.selectedtovalue.toString("dd-MM-yyyy")  # get date from QDateEdit
        self.cmbShiftId.setEnabled(False)
        # Variable Declarations

        # Function Declaration
        self.DisableMonthlySelection()
        self.DisableAlertPanel()
        self.on_click_DailyReport()

    def on_click_backhome(self):
        from Presentation.Py.MainMenu import MainMenu
        objmainscreen = MainMenu(self)
        objmainscreen.show()
        self.hide()

    def DisableMonthlySelection(self):
        self.todate.setVisible(False)
        self.lbltodate.setVisible(False)
        self.lblFromdateHeader.setVisible(False)
        self.lblDateHeader.setVisible(True)
        pass

    def EnableMonthlyReport(self):
        self.todate.setVisible(True)
        self.lbltodate.setVisible(True)
        self.lblFromdateHeader.setVisible(True)
        self.lblDateHeader.setVisible(False)

    def on_Chk_ShiftEnabled(self, checked):
        self.btnExport.setEnabled(False)
        self.tableWidget.setRowCount(0)
        self.tableWidget.setColumnCount(0)
        if checked:
            self.flgShiftDetail = True
        else:
            self.flgShiftDetail = False

    def onProductChanges(self, text):
        self.lblProductStatus.setVisible(False)
        self.tableWidget.setRowCount(0)
        self.tableWidget.setColumnCount(0)
        self.getProduct = text

    def DisableErrorStatus(self):
        self.lblShiftStatus.setVisible(False)
        self.lblProductStatus.setVisible(False)

    def DisableAlertPanel(self):
        self.lblAlertPanel.setVisible(False)
        self.gbReportMsg.setVisible(False)
        self.lblAlertMsg.setVisible(False)
        self.btnOk.setVisible(False)
        pass

    def EnableAlertPanel(self):
        self.lblAlertPanel.setVisible(True)
        self.gbReportMsg.setVisible(True)
        self.lblAlertMsg.setVisible(True)
        self.btnOk.setVisible(True)

    def LinkToBuzzer(self):
        call("echo " + str(1) + " > /dev/buzzer", shell=True)
        time.sleep(0.1)
        call("echo " + str(0) + " > /dev/buzzer", shell=True)

    def on_click_DailyReport(self):
        self.LinkToBuzzer()
        self.DisableMonthlySelection()
        self.DisableErrorStatus()
        self.tableWidget.setColumnCount(0)
        self.tableWidget.setRowCount(0)
        self.flgdaily = True
        self.flgMonthly = False
        self.fromdate.setDateTime(QDateTime.currentDateTime())
        self.fromdate.setDisplayFormat("dd/MM/yyyy")
        self.cmbShiftId.clear()
        geek_list = ["1", "2", "3"]
        self.cmbShiftId.addItems(geek_list)
        self.cmbShiftId.setEnabled(True)
        self.cmbShiftId.setCurrentIndex(-1)
        self.getShiftId = " "
        self.getProduct = " "

    def on_click_MonthlyReport(self):
        self.LinkToBuzzer()
        self.DisableErrorStatus()
        self.EnableMonthlyReport()
        self.tableWidget.setColumnCount(0)
        self.tableWidget.setRowCount(0)
        self.fromdate.setDateTime(QDateTime.currentDateTime())
        self.fromdate.setDisplayFormat("dd/MM/yyyy")
        self.todate.setDateTime(QDateTime.currentDateTime())
        self.todate.setDisplayFormat("dd/MM/yyyy")
        self.cmbShiftId.clear()
        geek_list = ["1", "2", "3"]
        self.cmbShiftId.addItems(geek_list)
        self.cmbShiftId.setCurrentIndex(-1)
        self.flgdaily = False
        self.flgMonthly = True
        self.getShiftId = " "
        self.getProduct = " "

    def onFromDateChanged(self, newfromDate):
        self.tableWidget.setColumnCount(0)
        self.tableWidget.setRowCount(0)
        self.cmbShiftId.setCurrentIndex(-1)
        self.cmbProduct.setCurrentIndex(-1)
        self.selectedfromdate = newfromDate.toString("dd-MM-yyyy")

    def onToDateChanged(self, newtoDate):
        self.tableWidget.setColumnCount(0)
        self.tableWidget.setRowCount(0)
        self.cmbShiftId.setCurrentIndex(-1)
        self.cmbProduct.setCurrentIndex(-1)
        self.selectedtodate = newtoDate.toString("dd-MM-yyyy")

    def on_change_ShiftId(self, text):
        self.lblShiftStatus.setVisible(False)
        self.tableWidget.setRowCount(0)
        self.tableWidget.setColumnCount(0)
        self.getShiftId = text
        self.cmbProduct.clear()
        self.cmbShiftId.setEnabled(True)
        if self.flgdaily:
            self.Result = ReportBL().GetDailyBasedReport(self.selectedfromdate, self.getShiftId)
            self.FillProduct(self.Result)
        else:
            self.Result = ReportBL().GetMonthlyBasedReport(self.selectedfromdate, self.selectedtodate, self.getShiftId)
            self.FillProduct(self.Result)
        pass

    def FillProduct(self, Result):
        for row_number, row_data in enumerate(Result):
            self.cmbProduct.addItems(row_data)
        pass

    def on_click_ok(self):
        self.LinkToBuzzer()
        self.btnExport.setEnabled(True)
        self.tableWidget.setColumnCount(0)
        self.tableWidget.setRowCount(0)
        if self.flgdaily:
            if self.selectedfromdate != " " and self.getShiftId != " " and self.getProduct != " ":
                if self.flgShiftDetail:
                    self.dailyShiftDetailReport()
                else:
                    self.dailyWithoutShiftDetailReport()
            else:
                if self.getShiftId == " ":
                    self.lblShiftStatus.setVisible(True)
                    self.lblShiftStatus.setPixmap(QPixmap(PixmapError))
                if self.getProduct == " ":
                    self.lblProductStatus.setVisible(True)
                    self.lblProductStatus.setPixmap(QPixmap(PixmapError))

        elif self.flgMonthly:
            if self.selectedfromdate != " " and self.selectedtodate != " " and self.getShiftId != " " and self.getProduct != " ":
                if self.flgShiftDetail:
                    self.monthlyShiftDetailReport()
                else:
                    self.monthlyWithoutShiftDetailReport()
            else:
                # QMessageBox.about(self, "CheckWeigher", "Data Not Available!!!")
                if self.getShiftId == " ":
                    self.lblShiftStatus.setVisible(True)
                    self.lblShiftStatus.setPixmap(QPixmap(PixmapError))
                if self.getProduct == " ":
                    self.lblProductStatus.setVisible(True)
                    self.lblProductStatus.setPixmap(QPixmap(PixmapError))

    def dailyShiftDetailReport(self):
        self.tableWidget.setColumnCount(7)
        self.tableWidget.setHorizontalHeaderLabels(
            ['SetWeight', 'ProductName', 'CurrentWeight', 'RecordTime', 'RecordDate', 'ShiftID', 'StatusID'])
        self.result = ReportBL().GetDailyshiftReport(self.selectedfromdate, self.getProduct, self.getShiftId)
        self.tableWidget.setRowCount(0)
        for row_number, row_data in enumerate(self.result):
            self.tableWidget.insertRow(row_number)
            for column_number, data in enumerate(row_data):
                self.tableWidget.setItem(row_number, column_number, QTableWidgetItem(str(data)))

    def monthlyShiftDetailReport(self):
        self.tableWidget.setColumnCount(7)
        self.tableWidget.setHorizontalHeaderLabels(
            ['SetWeight', 'ProductName', 'CurrentWeight', 'RecordTime', 'RecordDate', 'ShiftID', 'StatusID'])
        self.Result = ReportBL().GetMonthlyshiftReport(self.selectedfromdate, self.selectedtodate, self.getProduct,
                                                       self.getShiftId)
        self.tableWidget.setRowCount(0)
        for row_number, row_data in enumerate(self.Result):
            self.tableWidget.insertRow(row_number)
            for column_number, data in enumerate(row_data):
                self.tableWidget.setItem(row_number, column_number, QTableWidgetItem(str(data)))

    def dailyWithoutShiftDetailReport(self):
        self.Results = []
        self.tableWidget.setColumnCount(6)
        self.tableWidget.setHorizontalHeaderLabels(
            ['ProductName', 'ShiftID', 'TotalCount', 'AcceptCount', 'UnderCount', 'OverCount'])
        self.Results = ReportBL().GatDailyOverallReport(self.selectedfromdate, self.getProduct, self.getShiftId)
        if len(self.Results) > 0:
            self.tableWidget.setRowCount(0)
            for row_number, row_data in enumerate(self.Results[0]):
                self.tableWidget.insertRow(row_number)
                for column_number, data in enumerate(row_data):
                    self.tableWidget.setItem(row_number, column_number, QTableWidgetItem(str(data)))
                for row_number, row_data in enumerate(self.Results[1]):
                    for column_number, data in enumerate(row_data):
                        self.tableWidget.setItem(row_number, 3, QTableWidgetItem(str(data)))
                for row_number, row_data in enumerate(self.Results[2]):
                    for column_number, data in enumerate(row_data):
                        self.tableWidget.setItem(row_number, 4, QTableWidgetItem(str(data)))
                for row_number, row_data in enumerate(self.Results[3]):
                    for column_number, data in enumerate(row_data):
                        self.tableWidget.setItem(row_number, 5, QTableWidgetItem(str(data)))
        ReportBL().CloseConnection()

    def monthlyWithoutShiftDetailReport(self):
        self.Results = []
        self.tableWidget.setColumnCount(6)
        self.tableWidget.setHorizontalHeaderLabels(
            ['ProductName', 'ShiftID', 'TotalCount', 'AcceptCount', 'UnderCount', 'OverCount'])
        self.Results = ReportBL().GatMonthlyOverallReport(self.selectedfromdate, self.selectedtodate, self.getProduct,
                                                          self.getShiftId)
        if len(self.Results) > 0:
            self.tableWidget.setRowCount(0)
            for row_number, row_data in enumerate(self.Results[0]):
                self.tableWidget.insertRow(row_number)
                for column_number, data in enumerate(row_data):
                    self.tableWidget.setItem(row_number, column_number, QTableWidgetItem(str(data)))
                for row_number, row_data in enumerate(self.Results[1]):
                    for column_number, data in enumerate(row_data):
                        self.tableWidget.setItem(row_number, 3, QTableWidgetItem(str(data)))
                for row_number, row_data in enumerate(self.Results[2]):
                    for column_number, data in enumerate(row_data):
                        self.tableWidget.setItem(row_number, 4, QTableWidgetItem(str(data)))
                for row_number, row_data in enumerate(self.Results[3]):
                    for column_number, data in enumerate(row_data):
                        self.tableWidget.setItem(row_number, 5, QTableWidgetItem(str(data)))
        ReportBL().CloseConnection()

    def on_click_exportCsv(self):
        self.btnExport.setEnabled(False)
        self.lblReportCSVStatus.setVisible(False)
        device_list = os.listdir('/media/pi/')
        if device_list:
            for i, drive_name in enumerate(device_list):
                print(device_list)
                if drive_name:
                    GetDevice_name = drive_name
                    for j, path_name in enumerate(glob.glob('/media/pi/' + GetDevice_name)):
                        print(path_name)

                        folder_name = 'CHECKWEIGHER'
                        subfolder_name = 'Excel'
                        time = QDateTime.currentDateTime()
                        Date = time.toString('dd-MM-yyyy')
                        folder_to_save = path_name + '/' + folder_name + '/' + subfolder_name + '/' + Date + '/'
                        ReportHeader = ""
                        if os.path.isdir(folder_to_save):
                            if self.flgShiftDetail:
                                ReportHeader = 'Shift_Report.csv'
                            else:
                                ReportHeader = 'Operator_Report.csv'
                            with open(folder_to_save + ReportHeader, 'w+') as stream:
                                writer = csv.writer(stream, lineterminator='\n')
                                headers = []
                                ProjectHeader = []
                                header = []
                                ProjectHeader.append('')
                                ProjectHeader.append('')
                                ProjectHeader.append('')
                                ProjectHeader.append('CHECKWEIGHER')
                                ProjectHeader.append('\n')
                                ProjectHeader.append('\n')
                                writer.writerow(ProjectHeader)
                                ProjectHeader.clear()
                                if self.flgShiftDetail:
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('ShiftReport')
                                    ProjectHeader.append(Date)
                                    ProjectHeader.append('\n')
                                    ProjectHeader.append('\n')
                                else:
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('OperatorReport')
                                    ProjectHeader.append(Date)
                                    ProjectHeader.append('\n')
                                    ProjectHeader.append('\n')

                                writer.writerow(ProjectHeader)
                                ProjectHeader.clear()
                                for column in range(self.tableWidget.columnCount()):
                                    header = self.tableWidget.horizontalHeaderItem(column)
                                    if header is not None:
                                        headers.append(header.text())
                                    else:
                                        headers.append("Column " + str(column))
                                writer.writerow(headers)
                                for row in range(self.tableWidget.rowCount()):
                                    rowdata = []
                                    for column in range(self.tableWidget.columnCount()):
                                        item = self.tableWidget.item(row, column)
                                        if item is not None:
                                            rowdata.append(item.text())
                                        else:
                                            rowdata.append('')
                                    writer.writerow(rowdata)
                                self.lblReportCSVStatus.setVisible(True)
                                self.lblReportCSVStatus.setPixmap(QPixmap(QPixmap(PixmapVerified)))
                                self.EnableAlertPanel()
                                self.lblAlertMsg.setText("Data Exported Succesfully!!")

                        else:
                            os.makedirs(folder_to_save, True)
                            if self.flgShiftDetail:
                                ReportHeader = 'Shift_Report.csv'
                            else:
                                ReportHeader = 'Operator_Report.csv'
                            with open(folder_to_save + ReportHeader, 'w+') as stream:
                                writer = csv.writer(stream, lineterminator='\n')
                                headers = []
                                ProjectHeader = []
                                header = []
                                ProjectHeader.append('')
                                ProjectHeader.append('')
                                ProjectHeader.append('')
                                ProjectHeader.append('CHECKWEIGHER')
                                writer.writerow(ProjectHeader)
                                ProjectHeader.clear()
                                if self.flgShiftDetail:
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('ShiftReport')
                                    ProjectHeader.append(Date)
                                else:
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('')
                                    ProjectHeader.append('OperatorReport')
                                    ProjectHeader.append(Date)
                                writer.writerow(ProjectHeader)
                                ProjectHeader.clear()
                                for column in range(self.tableWidget.columnCount()):
                                    header = self.tableWidget.horizontalHeaderItem(column)
                                    if header is not None:
                                        headers.append(header.text())
                                    else:
                                        headers.append("Column " + str(column))
                                writer.writerow(headers)
                                for row in range(self.tableWidget.rowCount()):
                                    rowdata = []
                                    for column in range(self.tableWidget.columnCount()):
                                        item = self.tableWidget.item(row, column)
                                        if item is not None:
                                            rowdata.append(item.text())
                                        else:
                                            rowdata.append('')
                                    writer.writerow(rowdata)
                                self.lblReportCSVStatus.setVisible(True)
                                self.lblReportCSVStatus.setPixmap(QPixmap(PixmapVerified))
                                self.EnableAlertPanel()
                                self.lblAlertMsg.setText("Data Exported Succesfully!!")

        else:
            self.btnExport.setEnabled(True)
            self.EnableAlertPanel()
            self.lblAlertMsg.setText("No Devices Found!!")
            self.lblReportCSVStatus.setVisible(True)
            self.lblReportCSVStatus.setPixmap(QPixmap(PixmapError))

'''python
