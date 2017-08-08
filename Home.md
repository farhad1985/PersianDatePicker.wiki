Welcome to the PersianDatePicker wiki!


`import PersianDatePicker`

`@IBOutlet weak var txtDate: UITextField!`

`let persianDatePicker = PersianDatePickerView(frame: CGRect(x: 0, y: 0, width: 200, height: 200))`
`txtDate.inputView = persianDatePicker`
`persianDatePicker.onChange = { (year, month, day) in`
    `self.txtDate.text = "\(year)/\(month)/\(day)"`
`}`