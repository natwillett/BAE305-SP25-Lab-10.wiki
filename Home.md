# Laboratory Report for Lab 10 of BAE305 Spring 2025
# Lab 10 – Python and AI
* By: Abbie Davidson, Jilly Fortwengler, and Natalie Willett
* April 23rd, 2025

# Introduction

The goal of this lab was to develop user-friendly code that can efficiently locate specific information within a messy database, clean the data, and display the results. Using AI, we created a map that pinpoints station locations, maps of multiple characteristics, and created an app integrating those two features, all based on existing stream data from USGS. Finally, we created a repository on GitHub to store the lab report, which is saved as a wiki.

# Materials
- no specific materials were necessary for this lab, other than access to a reliable AI site

# Methods
## Assembly Procedures

**Part 1**
1. The goal of this part of the lab was to learn how to use the Python library to access a .csv file. To begin, we downloaded a file named station.csv from USGS.
2. While looking at the contents of the file, we noted each heading and the types of information stored in the database. We noted headings such as ______.
3. We then prompted ChatGPT 4.0_______ to generate a Python function that can access the database, filters by the name of the water quality measurement site and display information for the location of all sites without repeating.
4. Finally, we prompted ChatGPT 4.0 ____ to create a map with pinpoints of the location of each station in the database.

**Part 2**
1. The goal of part 2 of the lab was to access a different database that included water quality test results for each location. To start, we downloaded a file named narrowresult.csv from USGS.
2. While examining the file, we noted the information it contained. It held results of water quality tests such as __________.
3. We then prompted ChatGPT 4.0______ to generate a function in Python that could reference the database, filter for a desired water characteristic, and present results in a line plot. Each water quality measurement site was represented by a different color line, the x-axis represented time, and the y-axis represented the measured values.
4. Finally, we modified the code so that we could ask for two characteristics simultaneously.

**Part 3**
1. The goal of the final part of lab 10 was to develop a Streamlit app that allows a user to upload the station.csv and narrowresult.csv databases and search for contaminants. To begin, we set up a Streamlit environment on streamlit.io.
2. Next, we created a new repository on GitHub, and created a file called streamlit_app.py.
3. On Streamlit, we created an app with a main file path that led to the file we created on GitHub.
4. Then, we prompted ChatGPT ____ to create an app for Streamlit that could use the information in the databases to search for a specific contaminant, define a range of values and dates to search from, then update the map with the locations of sites that match the search criteria. Additionally, we wanted it to show time trends of the contaminant in all the stations shown on the map.

## Test Equipment
- a computer with internet access
- a python compiler and IDE like Anaconda Cloud or Google Colab

## Test Procedures

**Part 1**
1. 

**Part 2**
1. 

**Part 3**
1. To test our Streamlit app, we would use the Simple Browser window to run our app. We would then observe what parts of our app were not meeting the criteria that we told ChatGPT ____ to include. We initially ran into an issue where _____.

# Test Results

**Part 1**

The following prompts were used to get to our final code to create a map that pinpoints the location of every station in the database.

**Part 1: Prompt 1**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Generate a python function to filter the database.|ChatGPT- o3-mini-high|Hello will you please generate a Python function that accesses the database of the attached file , filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.|

**Part 1: Prompt 2**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Create a map to pinpoint the location of every station|ChatGPT- o3-mini-high|Hi can you please create a map that pinpoints the location of every station in the database.|

The following code was used to create the final station map. 

```cpp
import pandas as pd
import folium

def create_station_map(csv_file, output_html='station_map.html'):
    # Read the CSV file into a DataFrame
    df = pd.read_csv(csv_file)
    
    # Filter for relevant columns: station name, latitude, and longitude.
    df_filtered = df[['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure']]
    
    # Drop rows that do not have valid latitude and longitude values
    df_filtered = df_filtered.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])
    
    # Optionally, remove duplicate station entries
    df_filtered = df_filtered.drop_duplicates(subset=['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure'])
    
    # Calculate the center of the map by taking the mean of the coordinates
    center_lat = df_filtered['LatitudeMeasure'].mean()
    center_lon = df_filtered['LongitudeMeasure'].mean()
    
    # Create a folium map centered at the calculated mean coordinates
    station_map = folium.Map(location=[center_lat, center_lon], zoom_start=6)
    
    # Add a marker for each station
    for _, row in df_filtered.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=row['MonitoringLocationName']
        ).add_to(station_map)
    
    # Save the map to an HTML file (or display it in a Jupyter Notebook)
    station_map.save(output_html)
    print(f"Map has been saved to {output_html}")
    
    return station_map

# Example usage:
map_object = create_station_map('/mnt/data/station.csv')

```

The file created by this code is linked in our repository, and an image of the graph created is shown below. 

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-10/blob/main/Part%201%20Map.png">
</p>
<p align="center">
  <em>Figure X: Map of Station Locations</em>
</p>

**Part 2**

**Part 2: Prompt 1**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Generate a Python function that accesses the narrowresult.csv database and creates a plot of the characteristic vs time.|ChatGPT- o3-mini-high|Hi, can you please generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time|

The code generated by this that successfully created the graph with one characteristic is shown below.

```cpp
import pandas as pd
import matplotlib.pyplot as plt

def plot_water_quality_characteristic(csv_file, characteristic):
    """
    Reads a CSV file containing water quality data, filters the data for the specified water quality characteristic,
    and plots the measured values over time for each monitoring site.

    Parameters:
    - csv_file: str, path to the CSV file.
    - characteristic: str, the desired water quality characteristic to filter by (e.g., "pH", "Dissolved Oxygen").

    The CSV file is expected to contain at least the following columns:
      - 'CharacteristicName': The water quality characteristic measured.
      - 'ActivityStartDate': The date/time when the measurement was taken.
      - 'ResultMeasureValue': The numeric value of the measurement.
      - 'MonitoringLocationIdentifier': The name or identifier of the measurement site.
    """
    # Load the data
    df = pd.read_csv(csv_file)
    
    # Filter for the desired water quality characteristic
    df_char = df[df['CharacteristicName'] == characteristic].copy()
    
    if df_char.empty:
        print(f"No data found for characteristic: {characteristic}")
        return
    
    # Convert 'ActivityStartDate' to datetime format
    df_char['ActivityStartDate'] = pd.to_datetime(df_char['ActivityStartDate'], errors='coerce')
    
    # Convert the measured value to numeric
    df_char['ResultMeasureValue'] = pd.to_numeric(df_char['ResultMeasureValue'], errors='coerce')
    
    # Drop rows with invalid date or measurement values
    df_char.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'], inplace=True)
    
    # Create a plot
    plt.figure(figsize=(12, 6))
    
    # Group by each monitoring site and plot its time series
    for site, group in df_char.groupby('MonitoringLocationIdentifier'):
        group_sorted = group.sort_values('ActivityStartDate')
        plt.plot(group_sorted['ActivityStartDate'], group_sorted['ResultMeasureValue'], marker='o', label=site)
    
    plt.xlabel("Time")
    plt.ylabel("Measured Value")
    plt.title(f"Time Series for Water Quality Characteristic: {characteristic}")
    plt.legend(title="Site", bbox_to_anchor=(1.05, 1), loc='upper left')
    plt.tight_layout()
    plt.show()

# Example usage:
# plot_water_quality_characteristic('/mnt/data/narrowresult.csv', 'pH')

```

**Part 2: Prompt 2**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Create a code to select two characteristics and plot the results|ChatGPT- o3-mini-high|Could you please modify the code such that you can ask for two characteristics at the same time?|

The following code was used to plot both characteristics on one graph.

```cpp
import pandas as pd
import matplotlib.pyplot as plt

def plot_two_characteristics(csv_file, characteristic1, characteristic2):
    """
    Reads a CSV file containing water quality data, filters the data for two specified characteristics,
    and plots the measured values over time for each monitoring site in separate subplots.
    
    Parameters:
      - csv_file: str, path to the CSV file.
      - characteristic1: str, the first water quality characteristic to filter by.
      - characteristic2: str, the second water quality characteristic to filter by.
      
    The CSV file is expected to have at least the following columns:
      - 'CharacteristicName': The water quality characteristic measured.
      - 'ActivityStartDate': The date/time when the measurement was taken.
      - 'ResultMeasureValue': The numeric value of the measurement.
      - 'MonitoringLocationIdentifier': The name or identifier of the measurement site.
    """
    # Load the data
    df = pd.read_csv(csv_file)
    
    # Filter for the two desired characteristics
    df = df[df['CharacteristicName'].isin([characteristic1, characteristic2])].copy()
    
    # Convert 'ActivityStartDate' to datetime and 'ResultMeasureValue' to numeric
    df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'], errors='coerce')
    df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce')
    
    # Drop rows with invalid date or measurement values
    df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'], inplace=True)
    
    # Create two subplots, one for each characteristic
    fig, axes = plt.subplots(nrows=2, ncols=1, figsize=(12, 10), sharex=True)
    
    # Loop through each characteristic and its corresponding subplot
    for ax, char in zip(axes, [characteristic1, characteristic2]):
        df_char = df[df['CharacteristicName'] == char]
        # Group by site and plot each site's time series
        for site, group in df_char.groupby('MonitoringLocationIdentifier'):
            group_sorted = group.sort_values('ActivityStartDate')
            ax.plot(group_sorted['ActivityStartDate'], group_sorted['ResultMeasureValue'], marker='o', label=site)
        ax.set_title(f"Time Series for {char}")
        ax.set_ylabel("Measured Value")
        ax.legend(title="Site", bbox_to_anchor=(1.05, 1), loc='upper left')
    
    axes[-1].set_xlabel("Time")
    plt.tight_layout()
    plt.show()

# Example usage:
# plot_two_characteristics('/mnt/data/narrowresult.csv', 'pH', 'Dissolved Oxygen')

```

The following images show the graphs created by running the above code.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-10/blob/main/Graph%20with%201%20characteristic.png">
</p>
<p align="center">
  <em>Figure X: Generated Graph With One Characteristic</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-10/blob/main/Graph%20with%202%20characteristics.png">
</p>
<p align="center">
  <em>Figure X: Generated Graph With Two Characteristics</em>
</p>

**Part 3**

**Part 3: Prompt 1**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Create an app from streamlit to run the code we created in part 1 and 2|ChatGPT- o3-mini-high|Could you please develop a streamlit app that allows the user to upload both databases used in part 1 and part 2 to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. |

**Part 3: Prompt 2**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Debug the streamlit app to produce the map|Gemini Flash 2.0|hi queen!! please help me i am struggling with my code on streamlit to produce a map of the stations. how should i alter my code so that when the app runs it|

**Part 3: Prompt 3**
|Goal|Model|Prompt|
|-----------|----------|----------|
|Debug debug debug|Gemini Flash 2.0|how can we adjust the code so a map of filtered stations is produced every time a characteristic is selected|

The following code was used to create our streamlit app. 
```cpp
import streamlit as st
import pandas as pd
import folium
from streamlit_folium import st_folium
import matplotlib.pyplot as plt
import datetime

# Use caching to speed up file loading
@st.cache_data
def load_station_data(file):
    df = pd.read_csv(file)
    # Ensure valid coordinates are present
    df = df.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])
    return df

@st.cache_data
def load_narrowresult_data(file):
    df = pd.read_csv(file)
    # Convert dates and measurement values
    df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'], errors='coerce')
    df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce')
    # Remove rows with missing or invalid date/measurement info
    df = df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'])
    return df

# App title and instructions
st.title("Contaminant Analysis and Mapping")
st.write(
    "Upload the station database and the narrow result database. "
    "Then select a contaminant, set the measurement and date ranges, "
    "and view the map and trend plot for the selected contaminant."
)

# Sidebar file uploaders for both CSV databases
st.sidebar.header("Upload Databases")
station_file = st.sidebar.file_uploader("Upload Station Database (CSV)", type=["csv"])
narrowresult_file = st.sidebar.file_uploader("Upload Narrow Result Database (CSV)", type=["csv"])

if station_file is not None and narrowresult_file is not None:
    # Load data
    station_df = load_station_data(station_file)
    narrowresult_df = load_narrowresult_data(narrowresult_file)

    # --- Data Cleaning (Optional but Recommended) ---
    station_df["MonitoringLocationName"] = station_df["MonitoringLocationName"].str.strip().str.lower()
    narrowresult_df["MonitoringLocationName"] = narrowresult_df["MonitoringLocationName"].str.strip().str.lower()

    st.sidebar.header("Contaminant and Filter Options")
    # Get unique contaminants from the narrowresult database
    contaminants = narrowresult_df["CharacteristicName"].unique()
    selected_contaminant = st.sidebar.selectbox("Select Contaminant", contaminants)

    # Filter narrowresult data for the chosen contaminant
    filtered_initial = narrowresult_df[narrowresult_df["CharacteristicName"] == selected_contaminant]
    if filtered_initial.empty:
        st.error("No records found for the selected contaminant.")
    else:
        # Define measurement value range
        min_value = float(filtered_initial["ResultMeasureValue"].min())
        max_value = float(filtered_initial["ResultMeasureValue"].max())
        measurement_range = st.sidebar.slider(
            "Select Measurement Value Range",
            min_value=min_value, max_value=max_value,
            value=(min_value, max_value)
        )

        # Define date range (convert to date objects)
        min_date = filtered_initial["ActivityStartDate"].min().date()
        max_date = filtered_initial["ActivityStartDate"].max().date()
        date_range = st.sidebar.date_input(
            "Select Date Range", value=(min_date, max_date),
            min_value=min_date, max_value=max_date
        )
        if isinstance(date_range, tuple) and len(date_range) == 2:
            start_date, end_date = date_range
        else:
            start_date = min_date
            end_date = max_date

        # Filter narrowresult data by contaminant, measurement range, and date range
        mask = (
            (narrowresult_df["CharacteristicName"] == selected_contaminant) &
            (narrowresult_df["ResultMeasureValue"] >= measurement_range[0]) &
            (narrowresult_df["ResultMeasureValue"] <= measurement_range[1]) &
            (narrowresult_df["ActivityStartDate"].dt.date >= start_date) &
            (narrowresult_df["ActivityStartDate"].dt.date <= end_date)
        )
        filtered_df = narrowresult_df[mask]

        st.subheader("Filtered Data Overview")
        st.write(f"Total records: {len(filtered_df)}")

        # Get unique station names from the filtered narrowresult data
        station_names = filtered_df["MonitoringLocationName"].unique()
        # Filter station_df for these stations
        filtered_stations = station_df[station_df["MonitoringLocationName"].isin(station_names)].copy()
        filtered_stations["LatitudeMeasure"] = pd.to_numeric(filtered_stations["LatitudeMeasure"], errors='coerce')
        filtered_stations["LongitudeMeasure"] = pd.to_numeric(filtered_stations["LongitudeMeasure"], errors='coerce')
        filtered_stations = filtered_stations.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])

        st.subheader("Map of Stations (Based on Selected Characteristic)")
        if not filtered_stations.empty:
            # Compute center of the map for filtered stations
            center_lat_filtered = filtered_stations["LatitudeMeasure"].mean()
            center_lon_filtered = filtered_stations["LongitudeMeasure"].mean()
            m_filtered = folium.Map(location=[center_lat_filtered, center_lon_filtered], zoom_start=6)
            # Add markers for each station
            for _, row in filtered_stations.iterrows():
                folium.Marker(
                    location=[row["LatitudeMeasure"], row["LongitudeMeasure"]],
                    popup=row["MonitoringLocationName"]
                ).add_to(m_filtered)
            # Display the map using streamlit-folium
            st_folium(m_filtered, width=700, height=500, key="filtered_map") # Added a key
        else:
            st.write("No stations found with the selected criteria for this characteristic.")

        st.subheader("Trend Over Time")
        # Create a time-series plot for the selected contaminant, grouped by station
        fig, ax = plt.subplots(figsize=(12, 6))
        for site, group in filtered_df.groupby("MonitoringLocationName"):
            group_sorted = group.sort_values("ActivityStartDate")
            ax.plot(
                group_sorted["ActivityStartDate"],
                group_sorted["ResultMeasureValue"],
                marker="o", label=site
            )
        ax.set_xlabel("Time")
        ax.set_ylabel("Measured Value")
        ax.set_title(f"Trend Over Time for {selected_contaminant}")
        ax.legend(title="Station", bbox_to_anchor=(1.05, 1), loc="upper left")
        plt.tight_layout()
        st.pyplot(fig)
else:
    st.info("Please upload both databases (CSV files) in the sidebar to continue.")

```

XXXXXX URL FOR APP

# Discussion

In this lab we looked at how to combine the use of Python, AI-driven language models, and data visualization tools in solving practical bioenvironmental engineering problems, which in this case, is water quality data analysis. We learned how to prompt engineer and integrate code with streamlit to create a working app for our analysis. 
The key to prompt engineering is to understand what the data is like first so you know what to ask, and then be polite and professional in your questions. LLMs were trained in formal language, so the more polite you are, the better results you will get.

In part 1, we looked at how to use pandas library to work with the USGS station data to plot the data on a map. We learned the importance of understanding file structure and headers, as well as the need for efficient filtering and deduplication methods. In this part, we successfully created a map of all of the stations listed in the stations csv file. 

In part 2, we needed to parse a much larger dataset containing water quality results. We used python to filter for specific contaminants and visualize trends over time, we observed how data-driven insights can be generated quickly and effectively. Graphing the data revealed spatial and temporal patterns in water quality. After we created the one characteristic graph, we asked ChatGPT to modify the code to show two characteristics at once. Both graphs created by this part are shown in test results above. 

In part 3, we integrated part 1 and part 2 into a web-based data exploration tool using steamlit. This not only showcased the practical application of AI-assisted development but also emphasized the importance of user interface design in scientific communication. This app development provides an example of how modern tools can make complex data more accessible to a wide range of users, including researchers, stakeholders, and the general public. 

Overall, this lab emphasized the growing role of AI and open-source tools in the field of biosystems and environmental engineering. By engaging directly with data, automating complex filtering processes, and building interactive dashboards, we learned how computational tools can enhance decision-making and environmental monitoring in a practical, scalable way.

# Conclusion


