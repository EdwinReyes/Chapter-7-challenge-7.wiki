#include <iostream>
#include <iomanip>
using namespace std;


const int quarter = 4;
const int division = 6;
double findHighest(double[][quarter]);
double findChange(double[][quarter]);
double findAverage(double[]);
double findCompChange(double[]);

int main()
{
    double sales[division][quarter];
    double increasedec[division][quarter];
    double total[quarter];
    double average[quarter];
    double highest[division][quarter];
    double companyChange[quarter];

    for (int i = 0; i < quarter; i++)
    {
        for (int n = 0; n < division; n++)
        {
            cout << "Enter the sales amount for Quarter: " << i + 1 << " - Division: " << n + 1 << ": ";
            cin >> sales[n][i];

            total[i] += sales[n][i];
        }
    }

    for (int a = 0; a < quarter; a++)
    {
        for (int b = 0; b < division; b++)
        {
        highest[b][a] = findHighest(sales);
        increasedec[b][a] = findChange(sales);
        average[a] = findAverage(total);
        companyChange[quarter] = findCompChange(total);
        }
    }

    cout << setprecision(2) << fixed;

    for (int j = 0; j < quarter; j++)
    {
        for (int k = 0; k < division; k++)
        {
            cout << "\n\n\nquarter " << j + 1 << " sales for division " << k + 1 << ": " << sales[k][j] << endl;
            cout << "division " << k + 1 << "'s change from quarter " << j + 1 << " to " << j + 3 << ": " << increasedec[k][j] << endl;
            cout << "The division with the highest sales for quarter " << j + 1 << ": division " << highest[k][j] << endl;
            cout << "The total amount of sales for quarter " << j + 1 << ": " << total[j] << endl;
            cout << "The company's change from quarter " << j + 1 << " to " << j + 2 << endl;
            cout << "The average of all divisions for quarter " << j + 1 << average[j] << endl;
        }
    }

    return 0;
}

double findHighest(double sales[][quarter])
{
    double highest = sales[0][0];

    for (int i = 0; i < quarter; i++)
    {
        for (int n = 0; n < division; n++)
        {
            if (highest < sales[n][i])
            {
                highest = sales[n][i];
            }
        }
        return highest;
    }

}



double findAverage(double total[])
{
    double average;

    for (int i = 0; i < quarter; i++)
    {
        for (int n = 0; n < division; n++)
        {
            average = total[i] / division;
        }
        return average;
    }
}

double findCompChange(double total[])
{
    double change = 0;

    for (int i = 1; i < quarter; i++)
    {
        change = total[i] - total[i - 1];

        return change;
    }
}

double findChange(double sales[][quarter])
{
    double change = 0;

    for (int i = 1; i < quarter; i++)
    {
        for (int n = 0; n < division; n++)
        {
            change += sales[n][i] - sales[n - 1][i - 1];
        }
        return change;
    }
}
