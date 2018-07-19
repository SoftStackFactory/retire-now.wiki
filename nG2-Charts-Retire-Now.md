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

We want to rebuild the following array with the data in the data property and the 
```
public barChartData:any[] = [
		  {data: [65, 59, 80, 81, 56, 55, 40], label: 'Series A'},
                  {data: [28, 48, 40, 19, 86, 27, 90], label: 'Series B'}
];
```
## **Additional Resources**

[Ng2 Charts Documentation](https://valor-software.com/ng2-charts/)

