```mermaid
classDiagram
class ApplicationUser {
  +string Id
  +string UserName
  +string Email
  +string FullName
}

class Hall {
  +int Id
  +string Name
  +int Rows
  +int Columns
  +string Layout
}

class Seat {
  +int Id
  +int HallId
  +int RowIndex
  +int ColumnIndex
  +string Label
  +bool IsDisabledSeat
}

class Movie {
  +int Id
  +string Title
  +string Description
  +int DurationMinutes
}

class Genre {
  +int Id
  +string Name
}

class MovieGenre {
  +int MovieId
  +int GenreId
}

class Screening {
  +int Id
  +int MovieId
  +int HallId
  +DateTime StartsAt
  +DateTime EndsAt
  +decimal BasePrice
}

class Booking {
  +int Id
  +string UserId
  +int ScreeningId
  +DateTime CreatedAt
  +BookingStatus Status
  +decimal TotalPrice
}

class BookingSeat {
  +int BookingId
  +int SeatId
  +int ScreeningId
  +decimal Price
}

class BookingStatus {
  <<enum>>
  Pending
  Confirmed
  Cancelled
}

ApplicationUser "1" --> "many" Booking
Hall "1" --> "many" Seat
Hall "1" --> "many" Screening
Movie "1" --> "many" Screening
Movie "1" --> "many" MovieGenre
Genre "1" --> "many" MovieGenre
Screening "1" --> "many" Booking
Booking "1" --> "many" BookingSeat
Seat "1" --> "many" BookingSeat

```