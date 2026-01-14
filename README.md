# House-price-prediction
Predicting House prices based on the input features using logistic regression
## Dataset Overview

### Dataset Name
**Ames Housing Dataset**

### Description
The Ames Housing Dataset contains detailed information about residential properties in Ames, Iowa.  
It includes a mix of **numerical and categorical features** describing the size, quality, condition, and location of houses.  
This dataset is widely used for **house price prediction and regression-based machine learning projects**.

### Target Variable
- **SalePrice** – Final sale price of the house (in USD)

---

### Feature Categories

#### 1. Identification (Dropped)
These columns were removed as they do not contribute to price prediction:
- `Order` – Observation number  
- `PID` – Property identification number  

---

#### 2. Location & Lot Information
- `MS SubClass` – Type of dwelling  
- `MS Zoning` – Zoning classification  
- `Neighborhood` – Physical location within Ames  
- `Lot Frontage` – Linear feet of street connected to property  
- `Lot Area` – Lot size (square feet)  
- `Street` – Type of road access  
- `Lot Shape` – Shape of the lot  
- `Land Contour` – Flatness of property  
- `Utilities` – Utilities available  
- `Lot Config` – Lot configuration  
- `Land Slope` – Slope of the land  

---

#### 3. Building Structure & Quality
- `Overall Qual` – Overall material and finish quality  
- `Overall Cond` – Overall condition rating  
- `Year Built` – Original construction year  
- `Year Remod/Add` – Year of remodeling  
- `Roof Style` – Roof type  
- `Roof Matl` – Roof material  
- `Exterior 1st` – Primary exterior covering  
- `Exterior 2nd` – Secondary exterior covering  
- `Mas Vnr Type` – Masonry veneer type  
- `Mas Vnr Area` – Masonry veneer area  

---

#### 4. Basement Features
- `Bsmt Qual` – Basement height  
- `Bsmt Cond` – Basement condition  
- `Bsmt Exposure` – Basement exposure level  
- `BsmtFin Type 1` – Finished basement type  
- `BsmtFin SF 1` – Finished basement area  
- `BsmtFin Type 2` – Secondary finished basement type  
- `BsmtFin SF 2` – Secondary finished basement area  
- `Bsmt Unf SF` – Unfinished basement area  
- `Total Bsmt SF` – Total basement area  

---

#### 5. Living Area & Rooms
- `1st Flr SF` – First floor living area  
- `2nd Flr SF` – Second floor living area  
- `Low Qual Fin SF` – Low quality finished area  
- `Gr Liv Area` – Total above-ground living area  
- `Full Bath` – Number of full bathrooms  
- `Half Bath` – Number of half bathrooms  
- `Bedroom AbvGr` – Bedrooms above ground  
- `Kitchen AbvGr` – Kitchens above ground  
- `Kitchen Qual` – Kitchen quality  
- `TotRms AbvGrd` – Total rooms above ground  

---

#### 6. Garage Features
- `Garage Type` – Garage location  
- `Garage Yr Blt` – Year garage was built  
- `Garage Finish` – Interior garage finish  
- `Garage Cars` – Garage car capacity  
- `Garage Area` – Garage size (square feet)  
- `Garage Qual` – Garage quality  
- `Garage Cond` – Garage condition  

---

#### 7. Outdoor & Porch Areas
- `Wood Deck SF` – Wood deck area  
- `Open Porch SF` – Open porch area  
- `Enclosed Porch` – Enclosed porch area  
- `3Ssn Porch` – Three-season porch area  
- `Screen Porch` – Screen porch area  

---

#### 8. Sale Information
- `Sale Type` – Type of sale  
- `Sale Condition` – Condition of sale  
- `SalePrice` – **Target variable**

---

### Missing Values Handling
- Columns with excessive missing values were removed.
- Numerical missing values were filled using the **mean**.
- Categorical missing values were filled with **"Not mentioned"**.

---

### Dataset Usage
The dataset is used for:
- Exploratory Data Analysis (EDA)
- Feature engineering and preprocessing
- Training a **Linear Regression** model to predict house prices

