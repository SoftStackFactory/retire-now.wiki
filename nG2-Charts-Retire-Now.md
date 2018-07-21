## **Installation**

If you haven't already, run an npm install.

`npm install`

Add the Charts imports to the App Module if it isn't already present.

```
import { ChartsModule } from 'ng2-charts';  
```
```
In your App's module: 

imports: [  ChartsModule  ]
```

## **Importing Data**

We want to rebuild the following array with objects for each of the respective profiles we want to display. The object will have the monthly incomes displayed in the data property and the profile name for the respective label strings to replace the series A or series B in this example.
```
public barChartData:any[] = [
		  {data: [65, 59, 80, 81, 56, 55, 40], label: 'Series A'},
                  {data: [28, 48, 40, 19, 86, 27, 90], label: 'Series B'}
];
```
We also want to build an array in order to display the respective X axis ages of retirement, and how they might differ for the user.
```
public barChartLabels:string[] = ['65', '66', '67', '68', '69', '70'];
```

## **Additional Resources**

[Ng2 Charts Documentation](https://valor-software.com/ng2-charts/)

