# API Reference - @das-dui/api-client


# @das-dui/api-client

## Overview

The `@das-dui/api-client` package provides a convenient way to interact with the Sdui API. It abstracts away the complexities of making HTTP requests and handling authentication, allowing you to focus on building your application.

### Methods

#### `login`

```typescript
login({
  slink: string,
  identifier: string,
  password: string,
  showErrors?: boolean,
}): Promise<AxiosResponse<BaseResponse<LoginResponse.LoginToken>>>;
```

Logs in the user with the specified credentials.

#### `getLeadsByName`

```typescript
getLeadsByName({
  searchQuery: string,
}): Promise<AxiosResponse<BaseResponse<LeadsResponse.Lead[]>>>;
```

Retrieves leads by their name.

#### `getNewsByPage`

```typescript
getNewsByPage({
  page: number,
  userId?: number | string,
}): Promise<AxiosResponse<BaseResponse<NewsResponse.News[]>>>;
```

Retrieves news items for the specified page.

#### `getTimes`

```typescript
getTimes(): Promise<AxiosResponse<TimetableTimeResponse.TimetableTime[]>>;
```

Retrieves timetable times.

#### `getTimesCleanedUp`

```typescript
getTimesCleanedUp(): Promise<AxiosResponse<TimetableTimeResponse.TimetableTime[]>>;
```

Retrieves cleaned-up timetable times.

#### `getTimetableByDate`

```typescript
getTimetableByDate({
  from: Date | string,
  to: Date | string,
  userId?: number | string,
}): Promise<AxiosResponse<BaseResponse<TimetableResponse.Timetable>>>;
```

Retrieves the timetable for the specified date range.

#### `getUser`

```typescript
getUser(userId?: number | string): Promise<AxiosResponse<BaseResponse<UserResponse.User>>>;
```

Retrieves user data.

#### `getUserActivitySummary`

```typescript
getUserActivitySummary(userId?: number | string): Promise<AxiosResponse<BaseResponse<UserActivitySummaryResponse.ActivitySummary>>>;
```

Retrieves user activity summary.

#### `getClassbookEntry`

```typescript
getClassbookEntry({
  lessonId: number,
  date: Date | string,
}): Promise<AxiosResponse<BaseResponse<ClassbookEntryResponse.ClassbookEntry>>>;
```

Retrieves classbook entry for the specified lesson and date.

---
