# Datasets

This page explain all dataset used in this project. If another dataset is included in the repository, it should have a new section in this page to explain it.

## Datasets included

In this table is resumed all datasets included in the project, when they were included and who included them:

| Dataset name | Type dataset | Date posted | User |
|---|---|---|---|
|Mobile Frappe| App usage logs | 12 - May - 2017 | jljorro |
|Movie DePaulMovie| Movies | 12 - May - 2017 | jljorro |
|[InCarMusic](Datasets#incarmusic)| Music | 12 - May - 2017 | jljorro |
|Restaurant JapanRestaurant| Restaurants | 12 - May - 2017 | jljorro |
|Restaurant TijuanaRestaurant| Restaurants | 12 - May - 2017 | jljorro |
|Travel STS| Tourist POIs | 12 - May - 2017 | jljorro |
|[Travel TripAdvisor v1](Datasets#travel-tripadvisor-v1)| Hotels Reviews | 12 - May - 2017 | jljorro |
|[Travel TripAdvisor v2](Datasets#travel-tripadvisor-v2)| Hotels Reviews | 12 - May - 2017 | jljorro |

Next, it is explained each dataset in detail.

## InCarMusic

This dataset contains music ratings values. As context information this dataset has: **driving style, landscape, mood, natural phenomena, road type, sleepiness, traffic condition** and **weather**. The problem in this dataset is that for each user/rating there is only one context data, the rest is null. This dataset contains:
* 4012 ratings
* 42 users
* 139 songs

### Dataset configuration

The dataset is in an xls file. This file contains 4 sheets.
* *Contextual Rating* Contains all context ratings.
* *Context Factor* A set of questions and its context value.
* *Music Track* All songs with their descriptions.
* *Music Category* All music category contained in the dataset.

### Citation Information
 * **In General**

   *Baltrunas, Linas, et al.* **Incarmusic: Context-aware music recommendations in a car.** E-Commerce and Web Technologies. Springer Berlin Heidelberg, 2011. 89-100.

* **In Latex**

  ```
  @incollection{
    baltrunas2011incarmusic,
    title={Incarmusic: Context-aware music recommendations in a car},
    author={Baltrunas, Linas and Kaminskas, Marius and Ludwig, Bernd and Moling, Omar and Ricci, Francesco and Aydin, Aykan and L{\"u}ke, Karl-Heinz and Schwaiger, Roland},
    booktitle={E-Commerce and Web Technologies},
    pages={89--100},
    year={2011},
    publisher={Springer}
  }
  ```

## Travel TripAdvisor v1

This dataset contains online reviews on [Tripadvisor](https://www.tripadvisor.com/). All reviews are about hotels. The only context information is **trip type**. The values of this attribute are: *Family, Couples, Business, Solo travel* and *Friends*. This dataset contains:
* 4669 ratings.
* 1202 users.
* 1890 hotels.

### Dataset configuration

The dataset is in an xls file. Each row has the next information:
* *ID_User* user identity number.
* *USER_STATE* state where live the user. All data is from United States.
* *USER_TIMEZONE* United State timezone: *Eastern, Central, Mountain, Pacific*.
* *ID_HOTEL* hotel identity number.
* *HOTEL_CITY* city where is located the hotel.
* *HOTEL_STATE* state where is located the hotel.
* *TRIP_TYPE* number that represent the **trip type** (1 = *Family*, 2 = *Couples*, 3 = *Business*, 4 = *Solo trip*, 5 = *Friends*).
* *RATING* a rating value. From 1 to 5. 

### Citation Information
 * **In General**

   *Zheng, Y. and Burke, R. and Mobasher, B.* **Differential Context Relaxation for Context-aware Travel Recommendation**. 13th International Conference on Electronic Commerce and Web Technologies (EC-WEB 2012), pp. 88--99, 2012

* **In Latex**

  ```
  @inproceedings{
    zheng2012dcr,
    tittle={Differential Context Relaxation for Context-aware Travel Recommendation},
    author={Zheng, Y. and Burke, R. and Mobasher, B.},
    booktitle={13th International Conference on Electronic Commerce and Web Technologies (EC-WEB 2012)},
    doi = {10.1007/978-3-642-32273-0_8},
    pages={88--99},
    year={2012}
  }
  ```

## Travel TripAdvisor v2

This dataset is a second version of the last dataset. Like the first version, all reviews are about hotels. The only context information is **trip type**. The values of this attribute are: *Family, Couples, Business, Solo travel* and *Friends*. This dataset contains:
* 14175 ratings.
* 2731 users.
* 2269 hotels.

### Dataset configuration

The dataset is in an csv file. Each row has the next information:
* *UserID* user identity number.
* *ItemID* hotel identity number.
* *Rating* a rating value. From 1 to 5.
* *UserState* state where live the user. All data is from United States.
* *UserTimeZone* United State, Australia and Canada timezones.
* *ItemCity* city where is located the hotel.
* *ItemState* state where is located the hotel.
* *ItemTimeZone* United State timezones.
* *TripType* **trip type** value: *SOLO, COUPLES, FAMILY, BUSINESS* and *FRIENDS*.

### Citation Information
 * **In General**

   *Zheng, Y., Mobasher, B. and Burke, R.* **Contexts Recommendation Using Multi-label Classification**. Proceedings of the 13th IEEE/WIC/ACM International Conference on Web Intelligence (WI 2014), 2014

* **In Latex**

  ```
  @inproceedings{
    zheng2014contextrec,
    title={Contexts Recommendation Using Multi-label Classification},
    author={Zheng, Y. and Mobasher, B. and Burke, R.},
    booktitle={Proceedings of the 13th IEEE/WIC/ACM International Conference on Web Intelligence (WI 2014)},
    year={2014},
    organization={IEEE/WIC/ACM}
  }
  ```
