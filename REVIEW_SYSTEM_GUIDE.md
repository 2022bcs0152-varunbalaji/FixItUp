# Review System Implementation Guide

## Overview
A complete review and rating system has been added to FixItUp, allowing customers to rate and review workers after task completion.

## Features

### Backend (ASP.NET Core)

#### Review Model (`Models/Review.cs`)
- **Id**: Unique identifier
- **TaskId**: Reference to the completed task
- **CustomerId**: Customer who wrote the review
- **WorkerId**: Worker being reviewed
- **Rating**: 1-5 star rating
- **Comment**: Text review (optional)
- **IsVerified**: Indicates if review is from a completed task
- **CreatedAt**: Timestamp

#### API Endpoints (`Controllers/ReviewsController.cs`)

1. **POST /api/reviews**
   - Submit a new review
   - Validates task completion and ownership
   - Prevents duplicate reviews
   - Auto-updates worker trust score

2. **GET /api/reviews/worker/{workerId}**
   - Get all reviews for a specific worker
   - Returns review details with customer info

3. **GET /api/reviews/customer/{customerId}**
   - Get all reviews written by a customer

4. **GET /api/reviews/worker/{workerId}/summary**
   - Get rating summary with:
     - Average rating
     - Total review count
     - Rating distribution (5-star breakdown)

5. **GET /api/reviews/task/{taskId}**
   - Get review for a specific task

6. **PUT /api/reviews/{reviewId}**
   - Update existing review
   - Only the review author can update

7. **DELETE /api/reviews/{reviewId}**
   - Delete a review
   - Only the review author can delete

#### Auto-Update Worker Stats
When a review is submitted, updated, or deleted:
- Worker's **TrustScore** is recalculated (0-100 scale)
- **IsTopRated** badge is updated (4.5+ average = Top Rated)

### Frontend (Angular)

#### Review Model (`core/models/review.model.ts`)
TypeScript interfaces for:
- `Review`: Basic review data
- `ReviewWithDetails`: Review with customer/task info
- `CustomerReview`: Review with worker info
- `WorkerRatingSummary`: Aggregated ratings
- `CreateReviewDTO`: Data for creating reviews

#### Review Service (`core/services/review.service.ts`)
Handles all review API interactions:
```typescript
- createReview(reviewData)
- getWorkerReviews(workerId)
- getCustomerReviews(customerId)
- getWorkerRatingSummary(workerId)
- getTaskReview(taskId)
- updateReview(reviewId, reviewData)
- deleteReview(reviewId, customerId)
- renderStars(rating) // Helper method
```

#### UI Components

##### 1. Review Form Component (`shared/components/review-form/`)
Interactive form for submitting reviews:
- **Star Rating**: Click-to-rate with hover effects
- **Comment Box**: 500 character limit
- **Validation**: Ensures rating is selected
- **Real-time Feedback**: Rating text changes based on selection
- **Error Handling**: Displays validation and API errors

**Usage Example:**
```typescript
<app-review-form
  [taskId]="task.id"
  [customerId]="currentUser.id"
  [workerId]="task.assignedWorkerId"
  (reviewSubmitted)="onReviewSubmitted()"
  (cancelled)="closeReviewForm()">
</app-review-form>
```

##### 2. Review Display Component (`shared/components/review-display/`)
Displays worker reviews and rating summary:
- **Overall Rating**: Large rating display with stars
- **Rating Breakdown**: Visual bar chart of rating distribution
- **Review Cards**: Individual reviews with:
  - Customer name and avatar
  - Date (smart formatting: "2 days ago")
  - Star rating
  - Verified badge
  - Task category and title
  - Review comment

**Usage Example:**
```typescript
<app-review-display [workerId]="worker.id"></app-review-display>
```

## Integration Steps

### 1. Database Setup
Run the migration to create the Reviews table:
```bash
cd Backend/FixItUp-1
dotnet ef migrations add AddReviewsTable
dotnet ef database update
```

### 2. Customer Dashboard Integration
Add review functionality to completed tasks:

```typescript
// In customer dashboard component
import { ReviewFormComponent } from '../../../shared/components/review-form/review-form.component';

// Add to imports array
imports: [CommonModule, ReviewFormComponent]

// Add to template
<app-review-form 
  *ngIf="selectedTask.status === 'Completed' && !hasReview"
  [taskId]="selectedTask.id"
  [customerId]="currentUser.id"
  [workerId]="selectedTask.assignedWorkerId"
  (reviewSubmitted)="loadTasks()">
</app-review-form>
```

### 3. Worker Profile Integration
Display reviews on worker profiles:

```typescript
// In worker profile component
import { ReviewDisplayComponent } from '../../../shared/components/review-display/review-display.component';

// Add to imports
imports: [CommonModule, ReviewDisplayComponent]

// Add to template
<app-review-display [workerId]="workerId"></app-review-display>
```

### 4. Task Details Integration
Show existing review for a task:

```typescript
// Check if task has been reviewed
async checkTaskReview(taskId: number) {
  try {
    const review = await this.reviewService.getTaskReview(taskId);
    return review;
  } catch {
    return null;
  }
}
```

## Validation Rules

### Backend Validation
- ✅ Task must exist and be completed
- ✅ Only task customer can review
- ✅ Worker must be assigned to task
- ✅ Rating between 1-5
- ✅ One review per task
- ✅ Only review author can update/delete

### Frontend Validation
- ✅ Rating required (1-5 stars)
- ✅ Comment optional (max 500 chars)
- ✅ User must be logged in
- ✅ Task must be completed

## Worker Stats Calculation

### Trust Score
```
TrustScore = AverageRating × 20
Examples:
- 5.0 stars → TrustScore: 100
- 4.5 stars → TrustScore: 90
- 3.0 stars → TrustScore: 60
```

### Top Rated Badge
Worker receives **Top Rated** badge when:
- Average rating ≥ 4.5 stars
- Updated automatically on each review

## UI Features

### Star Rating
- Interactive click-to-rate
- Hover preview
- Visual feedback
- Rating labels: Poor, Fair, Good, Very Good, Excellent

### Review Cards
- Customer avatar with first letter
- Smart date formatting
- Verified badge for completed tasks
- Category and task title context

### Rating Summary
- Large overall rating display
- Visual bar chart breakdown
- Total review count
- Percentage distribution

## Testing Checklist

### Customer Flow
- [ ] Can submit review for completed task
- [ ] Cannot submit review for incomplete task
- [ ] Cannot submit duplicate review
- [ ] Can update own review
- [ ] Can delete own review
- [ ] Cannot review own tasks (if worker)

### Worker Profile
- [ ] Reviews display correctly
- [ ] Rating summary is accurate
- [ ] No reviews message shows when empty
- [ ] Reviews sorted by date (newest first)

### Admin View
- [ ] Can view all reviews (future feature)
- [ ] Can moderate reviews (future feature)

## Future Enhancements

1. **Photo Reviews**: Allow customers to upload photos with reviews
2. **Response System**: Let workers respond to reviews
3. **Helpful Votes**: Allow users to vote reviews helpful/unhelpful
4. **Review Filtering**: Filter by rating, date, category
5. **Review Moderation**: Admin panel to moderate inappropriate reviews
6. **Email Notifications**: Notify workers of new reviews
7. **Review Reminders**: Prompt customers to review after task completion

## API Response Examples

### Create Review (Success)
```json
{
  "message": "Review submitted successfully",
  "reviewId": 123
}
```

### Worker Rating Summary
```json
{
  "workerId": 456,
  "averageRating": 4.7,
  "totalReviews": 23,
  "ratingDistribution": {
    "five": 18,
    "four": 3,
    "three": 1,
    "two": 1,
    "one": 0
  }
}
```

### Worker Reviews
```json
[
  {
    "id": 1,
    "rating": 5,
    "comment": "Excellent work! Very professional.",
    "createdAt": "2026-02-05T10:30:00Z",
    "isVerified": true,
    "taskTitle": "Fix leaking faucet",
    "taskCategory": "Plumbing",
    "customerName": "John Doe",
    "customerId": 789
  }
]
```

## Styling

The review components use CSS custom properties for theming:
- `--primary-500`: Primary brand color
- `--text-primary`: Main text color
- `--text-medium`: Secondary text color
- `--text-light`: Tertiary text color
- `--secondary-50/100/200`: Background colors

## Error Handling

Common error messages:
- "Task not found"
- "Can only review completed tasks"
- "Only the customer who posted the task can review"
- "Review already submitted for this task"
- "Rating must be between 1 and 5"
- "Cannot update another user's review"

All errors are displayed in user-friendly format in the UI.

---

**Created:** February 6, 2026  
**Version:** 1.0  
**Status:** Production Ready ✅
