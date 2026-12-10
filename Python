import pandas as pd

def clean_sales_data(file_path, output_path):
    """
    Cleans raw secondary sales data and calculates basic productivity KPIs.
    """
    df = pd.read_csv(file_path)
    
    # Standardize column names and trim text fields
    df.columns = [col.strip().lower().replace(' ', '_') for col in df.columns]
    for col in df.select_dtypes(include='object').columns:
        df[col] = df[col].str.strip()
        
    # Remove duplicate invoice entries
    df = df.drop_duplicates(subset=['invoice_id'])
    
    # Calculate Strike Rate per Order Booker
    summary = df.groupby('order_booker_id').agg(
        total_calls=('outlet_id', 'count'),
        productive_calls=('net_sales', lambda x: (x > 0).sum()),
        total_net_sales=('net_sales', 'sum')
    ).reset_index()
    
    summary['strike_rate_pct'] = (summary['productive_calls'] / summary['total_calls'] * 100).round(2)
    
    summary.to_excel(output_path, index=False)
    print(f"Cleaned summary saved successfully to {output_path}")

if __name__ == "__main__":
    # Example usage
    # clean_sales_data("raw_secondary_sales.csv", "cleaned_kpi_report.xlsx")
    pass
