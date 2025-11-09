# Complete Django ORM Query Reference Guide

## Overview

This professional reference guide provides comprehensive documentation for Django ORM query operations, systematically covering fundamental through advanced database interaction patterns. The guide serves as both a learning resource and a practical reference for production-grade Django development.

## Methodology

Each query example follows a structured format designed for maximum clarity and practical application:

- **Technical Explanation**: Precise description of the query operation and its optimal use cases
- **SQL Translation**: Generated SQL statements for database-level understanding
- **Result Specification**: Typed return values with concrete examples
- **Access Patterns**: Recommended approaches for consuming query results in application code

## Target Audience

**Software Engineers** building scalable Django applications requiring efficient database operations

**Technical Leads** establishing ORM best practices and code standards within development teams

**Database Developers** transitioning to Django ORM from raw SQL or other ORMs

**System Architects** designing data access layers for Django-based enterprise applications

## Technical Coverage

### Core Query Operations
- Complete field lookup reference (exact, iexact, contains, range, isnull, regex)
- QuerySet methods and chain operations
- Model Manager customization patterns

### Aggregation & Analysis
- Statistical functions (Count, Avg, Sum, Max, Min, StdDev, Variance)
- Annotation techniques for computed fields
- Group-by operations and conditional aggregation

### Advanced Query Patterns
- Complex boolean logic with Q objects
- Field-level expressions using F objects
- Conditional expressions (Case/When/Value)
- Correlated subqueries with OuterRef and Exists
- Window functions for analytical queries

### Performance Optimization
- N+1 query prevention strategies
- Efficient relationship loading (select_related, prefetch_related)
- Query result streaming and pagination
- Index utilization and query planning

### Relational Operations
- Foreign key traversal and reverse relationships
- Many-to-many relationship handling
- Filtered relations and dynamic joins
- Query set operations (union, intersection, difference)

## Technical Specifications

**Query Examples**: 100+ production-ready patterns  
**Django Version Compatibility**: Based on current Django ORM API specification  
**Database Support**: PostgreSQL, MySQL, SQLite, Oracle (database-specific features noted)  
**Code Quality**: PEP 8 compliant with comprehensive inline documentation

---

## Table of Contents
1. [Model Setup](#model-setup)
2. [Basic Queries](#basic-queries)
3. [Field Lookups](#field-lookups)
4. [Aggregations](#aggregations)
5. [Annotations](#annotations)
6. [Complex Queries with Q Objects](#complex-queries-with-q-objects)
7. [F Expressions](#f-expressions)
8. [Case/When Expressions](#casewhen-expressions)
9. [Subqueries and OuterRef](#subqueries-and-outerref)
10. [Window Functions](#window-functions)
11. [Prefetch Related](#prefetch-related)
12. [Advanced Examples](#advanced-examples)

---

## Model Setup

```python
from django.db import models
from django.db.models import (
    Model, Manager, CharField, IntegerField, DateField, 
    DateTimeField, DecimalField, BooleanField, TextField,
    EmailField, ForeignKey, ManyToManyField, OneToOneField,
    CASCADE, PROTECT, SET_NULL, JSONField, Index, Q
)
from django.core.validators import MinValueValidator, MaxValueValidator
from django.utils.translation import gettext_lazy as _

# Best Practice Model Example
class Author(Model):
    """
    Author model representing book authors.
    
    Best Practices Demonstrated:
    - Docstring for model documentation
    - Verbose names for admin interface
    - Proper field constraints and validators
    - Custom manager for common queries
    - Meta class with ordering and indexes
    - __str__ method for readable representation
    """
    
    # Fields with best practices
    name = CharField(
        max_length=100,
        db_index=True,  # Index frequently queried field
        verbose_name=_("Author Name"),
        help_text=_("Full name of the author")
    )
    email = EmailField(
        unique=True,  # Ensure email uniqueness
        verbose_name=_("Email Address")
    )
    birth_date = DateField(
        verbose_name=_("Date of Birth"),
        null=True,
        blank=True  # Optional in forms
    )
    country = CharField(
        max_length=50,
        db_index=True,
        verbose_name=_("Country")
    )
    is_active = BooleanField(
        default=True,
        db_index=True,  # Index for filtering
        verbose_name=_("Active Status")
    )
    bio = TextField(
        blank=True,
        verbose_name=_("Biography")
    )
    
    # Timestamps (best practice)
    created_at = DateTimeField(
        auto_now_add=True,
        verbose_name=_("Created At")
    )
    updated_at = DateTimeField(
        auto_now=True,
        verbose_name=_("Updated At")
    )
    
    class Meta:
        # Database table name
        db_table = 'authors'
        
        # Verbose names for admin
        verbose_name = _("Author")
        verbose_name_plural = _("Authors")
        
        # Default ordering
        ordering = ['name']
        
        # Composite indexes for common queries
        indexes = [
            # Single field index
            Index(fields=['name']),
            
            # Composite index for common filter combination
            Index(fields=['country', 'is_active']),
            
            # Index with descending order
            Index(fields=['-created_at']),
            
            # Partial index (PostgreSQL)
            Index(
                fields=['email'],
                name='active_author_email_idx',
                condition=Q(is_active=True)
            ),
            
            # Index with custom name
            Index(
                fields=['country', 'name'],
                name='country_name_idx'
            ),
        ]
        
        # Constraints
        constraints = [
            # Ensure birth_date is in reasonable range
            models.CheckConstraint(
                check=Q(birth_date__gte='1900-01-01'),
                name='valid_birth_date'
            ),
        ]
        
        # Permissions
        permissions = [
            ("can_publish", "Can publish books"),
            ("can_verify_author", "Can verify author authenticity"),
        ]
        
        # Unique together (legacy, prefer UniqueConstraint)
        # unique_together = [['name', 'email']]
        
        # Order with respect to (for sortable relationships)
        # order_with_respect_to = 'publisher'
    
    # String representation (required)
    def __str__(self):
        return self.name
    
    # Absolute URL for detail view
    def get_absolute_url(self):
        from django.urls import reverse
        return reverse('author-detail', kwargs={'pk': self.pk})
    
    # Custom methods
    def get_full_name(self):
        """Returns the author's full name."""
        return self.name
    
    @property
    def book_count(self):
        """Returns the number of books written."""
        return self.books.count()
    
    # Clean method for validation
    def clean(self):
        from django.core.exceptions import ValidationError
        if self.birth_date and self.birth_date.year < 1900:
            raise ValidationError(_('Birth date must be after 1900'))
    
    # Save override (use with caution)
    def save(self, *args, **kwargs):
        # Custom logic before save
        self.name = self.name.strip().title()
        
        # Call parent save
        super().save(*args, **kwargs)
        
        # Custom logic after save (consider signals instead)
    
    # Delete override
    def delete(self, *args, **kwargs):
        # Custom logic before delete
        # Log deletion, cleanup, etc.
        super().delete(*args, **kwargs)


class Publisher(Model):
    """Publisher model with best practices."""
    
    name = CharField(
        max_length=200,
        unique=True,
        db_index=True,
        verbose_name=_("Publisher Name")
    )
    city = CharField(
        max_length=100,
        db_index=True,
        verbose_name=_("City")
    )
    founded_year = IntegerField(
        validators=[
            MinValueValidator(1800),
            MaxValueValidator(2100)
        ],
        verbose_name=_("Founded Year")
    )
    website = models.URLField(
        blank=True,
        verbose_name=_("Website")
    )
    
    # Timestamps
    created_at = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'publishers'
        verbose_name = _("Publisher")
        verbose_name_plural = _("Publishers")
        ordering = ['name']
        
        indexes = [
            Index(fields=['name']),
            Index(fields=['city', 'founded_year']),
        ]
    
    def __str__(self):
        return self.name


class Book(Model):
    """
    Book model demonstrating all relationship types and best practices.
    """
    
    # Primary fields
    title = CharField(
        max_length=200,
        db_index=True,
        verbose_name=_("Title")
    )
    
    # Foreign Key with best practices
    author = ForeignKey(
        Author,
        on_delete=CASCADE,  # Delete books when author deleted
        related_name='books',  # Reverse relation name
        related_query_name='book',  # Query name for filtering
        db_index=True,  # Automatically indexed
        verbose_name=_("Author")
    )
    
    # Foreign Key with different deletion behavior
    publisher = ForeignKey(
        Publisher,
        on_delete=PROTECT,  # Prevent deletion if books exist
        related_name='books',
        null=True,
        blank=True,
        verbose_name=_("Publisher")
    )
    
    # Numeric fields with validators
    price = DecimalField(
        max_digits=6,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name=_("Price")
    )
    pages = IntegerField(
        validators=[
            MinValueValidator(1),
            MaxValueValidator(10000)
        ],
        verbose_name=_("Page Count")
    )
    
    # Date fields
    published_date = DateField(
        db_index=True,
        verbose_name=_("Publication Date")
    )
    
    # Optional fields
    rating = DecimalField(
        max_digits=3,
        decimal_places=2,
        null=True,
        blank=True,
        validators=[
            MinValueValidator(0),
            MaxValueValidator(5)
        ],
        verbose_name=_("Rating")
    )
    
    # Boolean with index
    in_stock = BooleanField(
        default=True,
        db_index=True,
        verbose_name=_("In Stock")
    )
    
    # JSON field (PostgreSQL, MySQL 5.7+, SQLite 3.9+)
    metadata = JSONField(
        default=dict,
        blank=True,
        verbose_name=_("Metadata"),
        help_text=_("Additional book information in JSON format")
    )
    
    # Slug field for URLs
    slug = models.SlugField(
        max_length=200,
        unique=True,
        blank=True,
        verbose_name=_("Slug")
    )
    
    # File fields
    cover_image = models.ImageField(
        upload_to='book_covers/%Y/%m/',  # Organized by date
        null=True,
        blank=True,
        verbose_name=_("Cover Image")
    )
    
    # Timestamps
    created_at = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)
    
    # Custom manager
    objects = Manager()  # Default manager
    
    class Meta:
        db_table = 'books'
        verbose_name = _("Book")
        verbose_name_plural = _("Books")
        
        # Default ordering
        ordering = ['-published_date', 'title']
        
        # Get latest by
        get_latest_by = 'published_date'
        
        # Indexes for performance
        indexes = [
            # Single field indexes
            Index(fields=['title']),
            Index(fields=['published_date']),
            Index(fields=['-published_date']),  # Descending
            
            # Composite indexes for common queries
            Index(fields=['author', 'published_date']),
            Index(fields=['publisher', 'in_stock']),
            Index(fields=['in_stock', 'price']),
            
            # Covering index (includes additional fields)
            Index(
                fields=['title', 'author'],
                name='title_author_idx'
            ),
            
            # Partial index for active books
            Index(
                fields=['title'],
                name='in_stock_books_idx',
                condition=Q(in_stock=True)
            ),
            
            # Index for full-text search (PostgreSQL)
            # GinIndex(fields=['title'], name='title_gin_idx'),
        ]
        
        # Constraints
        constraints = [
            # Price must be positive
            models.CheckConstraint(
                check=Q(price__gte=0),
                name='price_positive'
            ),
            
            # Rating must be between 0 and 5
            models.CheckConstraint(
                check=Q(rating__gte=0) & Q(rating__lte=5) | Q(rating__isnull=True),
                name='valid_rating'
            ),
            
            # Pages must be reasonable
            models.CheckConstraint(
                check=Q(pages__gte=1) & Q(pages__lte=10000),
                name='pages_range'
            ),
            
            # Unique constraint
            models.UniqueConstraint(
                fields=['title', 'author'],
                name='unique_title_per_author'
            ),
            
            # Conditional unique constraint
            models.UniqueConstraint(
                fields=['slug'],
                condition=Q(in_stock=True),
                name='unique_slug_for_in_stock'
            ),
        ]
        
        # Permissions
        permissions = [
            ("can_discount", "Can apply discounts"),
            ("can_mark_featured", "Can mark book as featured"),
        ]
    
    def __str__(self):
        return f"{self.title} by {self.author.name}"
    
    def get_absolute_url(self):
        from django.urls import reverse
        return reverse('book-detail', kwargs={'slug': self.slug})
    
    @property
    def is_bestseller(self):
        """Check if book is a bestseller based on orders."""
        return self.orders.count() > 100
    
    @property
    def price_per_page(self):
        """Calculate price per page."""
        if self.pages:
            return self.price / self.pages
        return 0
    
    def clean(self):
        from django.core.exceptions import ValidationError
        
        # Custom validation
        if self.published_date and self.published_date.year < 1800:
            raise ValidationError(_('Published date is too old'))
        
        if self.price and self.price > 1000:
            raise ValidationError(_('Price is too high'))
    
    def save(self, *args, **kwargs):
        # Auto-generate slug if not provided
        if not self.slug:
            from django.utils.text import slugify
            self.slug = slugify(self.title)
        
        # Call clean method
        self.full_clean()
        
        super().save(*args, **kwargs)


class Review(Model):
    """Review model with foreign key relationships."""
    
    book = ForeignKey(
        Book,
        on_delete=CASCADE,
        related_name='reviews',
        db_index=True,
        verbose_name=_("Book")
    )
    reviewer_name = CharField(
        max_length=100,
        verbose_name=_("Reviewer Name")
    )
    rating = IntegerField(
        validators=[
            MinValueValidator(1),
            MaxValueValidator(5)
        ],
        db_index=True,
        verbose_name=_("Rating")
    )
    comment = TextField(
        verbose_name=_("Comment")
    )
    is_verified = BooleanField(
        default=False,
        db_index=True,
        verbose_name=_("Verified Purchase")
    )
    
    # Timestamps
    created_at = DateTimeField(
        auto_now_add=True,
        db_index=True
    )
    updated_at = DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'reviews'
        verbose_name = _("Review")
        verbose_name_plural = _("Reviews")
        ordering = ['-created_at']
        get_latest_by = 'created_at'
        
        indexes = [
            Index(fields=['book', '-created_at']),
            Index(fields=['rating', 'is_verified']),
            Index(fields=['-created_at']),
        ]
        
        constraints = [
            models.CheckConstraint(
                check=Q(rating__gte=1) & Q(rating__lte=5),
                name='valid_rating_range'
            ),
        ]
    
    def __str__(self):
        return f"Review by {self.reviewer_name} for {self.book.title}"


class Order(Model):
    """Order model demonstrating ManyToMany relationships."""
    
    STATUS_CHOICES = [
        ('pending', _('Pending')),
        ('processing', _('Processing')),
        ('shipped', _('Shipped')),
        ('delivered', _('Delivered')),
        ('cancelled', _('Cancelled')),
    ]
    
    customer_name = CharField(
        max_length=100,
        db_index=True,
        verbose_name=_("Customer Name")
    )
    customer_email = EmailField(
        verbose_name=_("Customer Email")
    )
    
    # ManyToMany relationship
    books = ManyToManyField(
        Book,
        related_name='orders',
        through='OrderItem',  # Through table for additional fields
        verbose_name=_("Books")
    )
    
    status = CharField(
        max_length=20,
        choices=STATUS_CHOICES,
        default='pending',
        db_index=True,
        verbose_name=_("Status")
    )
    
    total_amount = DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name=_("Total Amount")
    )
    
    # Timestamps
    order_date = DateTimeField(
        auto_now_add=True,
        db_index=True
    )
    updated_at = DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'orders'
        verbose_name = _("Order")
        verbose_name_plural = _("Orders")
        ordering = ['-order_date']
        get_latest_by = 'order_date'
        
        indexes = [
            Index(fields=['-order_date']),
            Index(fields=['customer_email', 'status']),
            Index(fields=['status', '-order_date']),
        ]
        
        constraints = [
            models.CheckConstraint(
                check=Q(total_amount__gte=0),
                name='total_amount_positive'
            ),
        ]
    
    def __str__(self):
        return f"Order #{self.pk} - {self.customer_name}"


class OrderItem(Model):
    """Through model for Order-Book ManyToMany relationship."""
    
    order = ForeignKey(
        Order,
        on_delete=CASCADE,
        related_name='items'
    )
    book = ForeignKey(
        Book,
        on_delete=PROTECT,
        related_name='order_items'
    )
    quantity = IntegerField(
        default=1,
        validators=[MinValueValidator(1)]
    )
    price_at_purchase = DecimalField(
        max_digits=6,
        decimal_places=2,
        help_text=_("Price when order was placed")
    )
    
    class Meta:
        db_table = 'order_items'
        verbose_name = _("Order Item")
        verbose_name_plural = _("Order Items")
        unique_together = [['order', 'book']]
        
        indexes = [
            Index(fields=['order', 'book']),
        ]
    
    def __str__(self):
        return f"{self.quantity}x {self.book.title}"
    
    @property
    def subtotal(self):
        return self.quantity * self.price_at_purchase


# Abstract Base Model (Best Practice for common fields)
class TimeStampedModel(Model):
    """Abstract base model with timestamp fields."""
    
    created_at = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True  # This model won't create a database table


# Using Abstract Base Model
class Category(TimeStampedModel):
    """Category model using abstract base."""
    
    name = CharField(max_length=100, unique=True)
    slug = models.SlugField(unique=True)
    description = TextField(blank=True)
    parent = ForeignKey(
        'self',
        on_delete=CASCADE,
        null=True,
        blank=True,
        related_name='children'
    )
    
    class Meta:
        db_table = 'categories'
        verbose_name = _("Category")
        verbose_name_plural = _("Categories")
        ordering = ['name']
    
    def __str__(self):
        return self.name
```

---

## Basic Queries

### Simple Retrieval

```python
# Get all books
# Explanation: Retrieves all Book objects from database
# SQL: SELECT * FROM book;
all_books = Book.objects.all()
# Result: <QuerySet [<Book: Book object (1)>, <Book: Book object (2)>, ...]>

# Get a single book by ID
# Explanation: Gets exactly one book with id=1, raises DoesNotExist if not found
# SQL: SELECT * FROM book WHERE id = 1 LIMIT 1;
book = Book.objects.get(id=1)
# Result: <Book: Book object (1)>

# Get first/last book
# Explanation: Returns the first book ordered by primary key
# SQL: SELECT * FROM book ORDER BY id ASC LIMIT 1;
first_book = Book.objects.first()
# Result: <Book: Book object (1)> or None if no books exist

# Explanation: Returns the last book ordered by primary key
# SQL: SELECT * FROM book ORDER BY id DESC LIMIT 1;
last_book = Book.objects.last()
# Result: <Book: Book object (10)> or None

# Filter books by price
# Explanation: Returns all books with price less than 20
# SQL: SELECT * FROM book WHERE price < 20;
cheap_books = Book.objects.filter(price__lt=20)
# Result: <QuerySet [<Book: Django Basics>, <Book: Python Guide>, ...]>

# Exclude books
# Explanation: Returns all books EXCEPT those with price less than 20
# SQL: SELECT * FROM book WHERE NOT (price < 20);
expensive_books = Book.objects.exclude(price__lt=20)
# Result: <QuerySet [<Book: Advanced Django>, <Book: Pro Python>, ...]>

# Count books
# Explanation: Returns the total number of books
# SQL: SELECT COUNT(*) FROM book;
book_count = Book.objects.count()
# Result: 150

# Check if books exist
# Explanation: Returns True if any books exist, False otherwise
# SQL: SELECT 1 FROM book LIMIT 1;
has_books = Book.objects.exists()
# Result: True

# Get specific fields only (values)
# Explanation: Returns dictionaries with only specified fields
# SQL: SELECT title, price FROM book;
book_data = Book.objects.values('title', 'price')
# Result: <QuerySet [{'title': 'Django Basics', 'price': Decimal('15.99')}, ...]>

# Get specific fields as tuples (values_list)
# Explanation: Returns tuples instead of dictionaries
# SQL: SELECT title, price FROM book;
book_tuples = Book.objects.values_list('title', 'price')
# Result: <QuerySet [('Django Basics', Decimal('15.99')), ('Python Guide', Decimal('19.99')), ...]>

# Get flat list of single field
# Explanation: Returns a flat list of titles (not tuples)
# SQL: SELECT title FROM book;
titles = Book.objects.values_list('title', flat=True)
# Result: <QuerySet ['Django Basics', 'Python Guide', 'Advanced Django', ...]>
```

---

## Field Lookups

```python
from django.db.models import lookups

# Exact match
# Explanation: Gets books with exact title match (case-sensitive)
# SQL: SELECT * FROM book WHERE title = 'Django Basics';
exact_match = Book.objects.filter(title__exact='Django Basics')
# Result: <QuerySet [<Book: Django Basics>]>

# Case-insensitive exact match
# Explanation: Gets books with exact title match (case-INsensitive)
# SQL: SELECT * FROM book WHERE UPPER(title) = UPPER('django basics');
iexact_match = Book.objects.filter(title__iexact='django basics')
# Result: <QuerySet [<Book: Django Basics>, <Book: DJANGO BASICS>]>

# Contains
# Explanation: Gets books where title contains 'Django' (case-sensitive)
# SQL: SELECT * FROM book WHERE title LIKE '%Django%';
contains = Book.objects.filter(title__contains='Django')
# Result: <QuerySet [<Book: Django Basics>, <Book: Advanced Django>, ...]>

# Case-insensitive contains
# Explanation: Gets books where title contains 'django' (case-INsensitive)
# SQL: SELECT * FROM book WHERE UPPER(title) LIKE UPPER('%django%');
icontains = Book.objects.filter(title__icontains='django')
# Result: <QuerySet [<Book: Django Basics>, <Book: DJANGO GUIDE>, ...]>

# Starts with
# Explanation: Gets books where title starts with 'Python'
# SQL: SELECT * FROM book WHERE title LIKE 'Python%';
startswith = Book.objects.filter(title__startswith='Python')
# Result: <QuerySet [<Book: Python Guide>, <Book: Python Advanced>, ...]>

# Ends with
# Explanation: Gets books where title ends with 'Guide'
# SQL: SELECT * FROM book WHERE title LIKE '%Guide';
endswith = Book.objects.filter(title__endswith='Guide')
# Result: <QuerySet [<Book: Python Guide>, <Book: Django Guide>, ...]>

# Greater than
# Explanation: Gets books with price greater than 25
# SQL: SELECT * FROM book WHERE price > 25;
gt = Book.objects.filter(price__gt=25)
# Result: <QuerySet [<Book: Advanced Django>, <Book: Pro Python>, ...]>

# Greater than or equal
# Explanation: Gets books with price >= 25
# SQL: SELECT * FROM book WHERE price >= 25;
gte = Book.objects.filter(price__gte=25)
# Result: <QuerySet [<Book: Django Pro>, ...]>

# Less than
# Explanation: Gets books with price < 20
# SQL: SELECT * FROM book WHERE price < 20;
lt = Book.objects.filter(price__lt=20)
# Result: <QuerySet [<Book: Django Basics>, ...]>

# Less than or equal
# Explanation: Gets books with price <= 20
# SQL: SELECT * FROM book WHERE price <= 20;
lte = Book.objects.filter(price__lte=20)
# Result: <QuerySet [<Book: Django Basics>, <Book: Simple Python>, ...]>

# In a list
# Explanation: Gets books with id in the given list
# SQL: SELECT * FROM book WHERE id IN (1, 3, 5);
in_list = Book.objects.filter(id__in=[1, 3, 5])
# Result: <QuerySet [<Book: Book object (1)>, <Book: Book object (3)>, <Book: Book object (5)>]>

# Range (between)
# Explanation: Gets books with price between 10 and 30 (inclusive)
# SQL: SELECT * FROM book WHERE price BETWEEN 10 AND 30;
in_range = Book.objects.filter(price__range=(10, 30))
# Result: <QuerySet [<Book: Django Basics>, <Book: Python Guide>, ...]>

# Date lookups
# Explanation: Gets books published in year 2023
# SQL: SELECT * FROM book WHERE EXTRACT(YEAR FROM published_date) = 2023;
year_books = Book.objects.filter(published_date__year=2023)
# Result: <QuerySet [<Book: Django 2023>, <Book: Python 2023>, ...]>

# Explanation: Gets books published in January
# SQL: SELECT * FROM book WHERE EXTRACT(MONTH FROM published_date) = 1;
month_books = Book.objects.filter(published_date__month=1)
# Result: <QuerySet [<Book: January Book 1>, <Book: January Book 2>, ...]>

# Explanation: Gets books published on 15th day of any month
# SQL: SELECT * FROM book WHERE EXTRACT(DAY FROM published_date) = 15;
day_books = Book.objects.filter(published_date__day=15)
# Result: <QuerySet [<Book: Mid-month Book>, ...]>

# IS NULL / IS NOT NULL
# Explanation: Gets books without a rating (NULL)
# SQL: SELECT * FROM book WHERE rating IS NULL;
null_rating = Book.objects.filter(rating__isnull=True)
# Result: <QuerySet [<Book: Unrated Book 1>, <Book: Unrated Book 2>, ...]>

# Explanation: Gets books with a rating (NOT NULL)
# SQL: SELECT * FROM book WHERE rating IS NOT NULL;
has_rating = Book.objects.filter(rating__isnull=False)
# Result: <QuerySet [<Book: Rated Book 1>, <Book: Rated Book 2>, ...]>

# Regex match
# Explanation: Gets books where title matches regex pattern
# SQL: SELECT * FROM book WHERE title ~ '^[Pp]ython';
regex = Book.objects.filter(title__regex=r'^[Pp]ython')
# Result: <QuerySet [<Book: Python Guide>, <Book: python basics>, ...]>

# Case-insensitive regex
# Explanation: Gets books where title matches regex (case-insensitive)
# SQL: SELECT * FROM book WHERE title ~* '^python';
iregex = Book.objects.filter(title__iregex=r'^python')
# Result: <QuerySet [<Book: Python Guide>, <Book: PYTHON BASICS>, ...]>
```

---

## Aggregations

```python
from django.db.models import (
    Avg, Count, Max, Min, Sum, StdDev, Variance
)

# Count all books
# Explanation: Counts total number of books
# SQL: SELECT COUNT(*) FROM book;
total_books = Book.objects.aggregate(total=Count('id'))
# Result: {'total': 150}

# Average price
# Explanation: Calculates average price of all books
# SQL: SELECT AVG(price) FROM book;
avg_price = Book.objects.aggregate(average_price=Avg('price'))
# Result: {'average_price': Decimal('24.50')}

# Maximum price
# Explanation: Finds the highest book price
# SQL: SELECT MAX(price) FROM book;
max_price = Book.objects.aggregate(max_price=Max('price'))
# Result: {'max_price': Decimal('49.99')}

# Minimum price
# Explanation: Finds the lowest book price
# SQL: SELECT MIN(price) FROM book;
min_price = Book.objects.aggregate(min_price=Min('price'))
# Result: {'min_price': Decimal('9.99')}

# Sum of all prices
# Explanation: Calculates total value of all books
# SQL: SELECT SUM(price) FROM book;
total_value = Book.objects.aggregate(total_value=Sum('price'))
# Result: {'total_value': Decimal('3675.00')}

# Standard deviation
# Explanation: Calculates standard deviation of book prices
# SQL: SELECT STDDEV(price) FROM book;
std_dev = Book.objects.aggregate(price_stddev=StdDev('price'))
# Result: {'price_stddev': 12.45}

# Variance
# Explanation: Calculates variance of book prices
# SQL: SELECT VARIANCE(price) FROM book;
variance = Book.objects.aggregate(price_variance=Variance('price'))
# Result: {'price_variance': 155.00}

# Multiple aggregations
# Explanation: Performs multiple aggregate calculations in one query
# SQL: SELECT COUNT(*), AVG(price), MAX(price), MIN(price) FROM book;
stats = Book.objects.aggregate(
    total=Count('id'),
    avg_price=Avg('price'),
    max_price=Max('price'),
    min_price=Min('price')
)
# Result: {'total': 150, 'avg_price': Decimal('24.50'), 'max_price': Decimal('49.99'), 'min_price': Decimal('9.99')}

# Count with filter
# Explanation: Counts only in-stock books
# SQL: SELECT COUNT(*) FROM book WHERE in_stock = TRUE;
in_stock_count = Book.objects.filter(in_stock=True).aggregate(count=Count('id'))
# Result: {'count': 120}
```

---

## Annotations

```python
from django.db.models import Count, Avg, Sum, F

# Annotate each author with book count
# Explanation: Adds 'num_books' field to each Author showing their book count
# SQL: SELECT author.*, COUNT(book.id) as num_books FROM author 
#      LEFT JOIN book ON author.id = book.author_id GROUP BY author.id;
authors_with_count = Author.objects.annotate(num_books=Count('books'))
# Result: <QuerySet [<Author: John (num_books=5)>, <Author: Jane (num_books=3)>, ...]>
# Access: authors_with_count[0].num_books → 5

# Annotate authors with average book price
# Explanation: Adds 'avg_book_price' to each Author
# SQL: SELECT author.*, AVG(book.price) as avg_book_price FROM author
#      LEFT JOIN book ON author.id = book.author_id GROUP BY author.id;
authors_avg_price = Author.objects.annotate(avg_book_price=Avg('books__price'))
# Result: <QuerySet [<Author: John (avg_book_price=29.99)>, ...]>
# Access: authors_avg_price[0].avg_book_price → Decimal('29.99')

# Annotate books with review count
# Explanation: Adds 'review_count' field to each Book
# SQL: SELECT book.*, COUNT(review.id) as review_count FROM book
#      LEFT JOIN review ON book.id = review.book_id GROUP BY book.id;
books_with_reviews = Book.objects.annotate(review_count=Count('reviews'))
# Result: <QuerySet [<Book: Django (review_count=15)>, <Book: Python (review_count=8)>, ...]>
# Access: books_with_reviews[0].review_count → 15

# Annotate with average rating from reviews
# Explanation: Adds 'avg_review_rating' from related reviews
# SQL: SELECT book.*, AVG(review.rating) as avg_review_rating FROM book
#      LEFT JOIN review ON book.id = review.book_id GROUP BY book.id;
books_avg_rating = Book.objects.annotate(avg_review_rating=Avg('reviews__rating'))
# Result: <QuerySet [<Book: Django (avg_review_rating=4.5)>, ...]>
# Access: books_avg_rating[0].avg_review_rating → 4.5

# Annotate and filter
# Explanation: Get authors with more than 3 books
# SQL: SELECT author.*, COUNT(book.id) as num_books FROM author
#      LEFT JOIN book ON author.id = book.author_id 
#      GROUP BY author.id HAVING COUNT(book.id) > 3;
prolific_authors = Author.objects.annotate(
    num_books=Count('books')
).filter(num_books__gt=3)
# Result: <QuerySet [<Author: John (num_books=5)>, <Author: Sarah (num_books=4)>]>

# Annotate with total revenue per book
# Explanation: Calculates total revenue (price * order count) for each book
# SQL: SELECT book.*, (book.price * COUNT(order.id)) as total_revenue
#      FROM book LEFT JOIN order_books ON book.id = order_books.book_id
#      GROUP BY book.id;
book_revenue = Book.objects.annotate(
    order_count=Count('orders'),
    total_revenue=F('price') * Count('orders')
)
# Result: <QuerySet [<Book: Django (total_revenue=450.00)>, ...]>
# Access: book_revenue[0].total_revenue → Decimal('450.00')
```

---

## Complex Queries with Q Objects

```python
from django.db.models import Q

# OR condition
# Explanation: Gets books with price < 20 OR pages > 500
# SQL: SELECT * FROM book WHERE price < 20 OR pages > 500;
cheap_or_long = Book.objects.filter(Q(price__lt=20) | Q(pages__gt=500))
# Result: <QuerySet [<Book: Cheap Book>, <Book: Long Book>, ...]>

# AND condition (explicit)
# Explanation: Gets books with price < 30 AND in_stock = True
# SQL: SELECT * FROM book WHERE price < 30 AND in_stock = TRUE;
affordable_available = Book.objects.filter(Q(price__lt=30) & Q(in_stock=True))
# Result: <QuerySet [<Book: Available Book 1>, <Book: Available Book 2>, ...]>

# NOT condition
# Explanation: Gets books NOT published in 2023
# SQL: SELECT * FROM book WHERE NOT (EXTRACT(YEAR FROM published_date) = 2023);
not_2023 = Book.objects.filter(~Q(published_date__year=2023))
# Result: <QuerySet [<Book: 2022 Book>, <Book: 2024 Book>, ...]>

# Complex combination
# Explanation: (price < 20 OR rating > 4.5) AND in_stock = True
# SQL: SELECT * FROM book WHERE (price < 20 OR rating > 4.5) AND in_stock = TRUE;
complex_query = Book.objects.filter(
    (Q(price__lt=20) | Q(rating__gt=4.5)) & Q(in_stock=True)
)
# Result: <QuerySet [<Book: Great Cheap Book>, <Book: Excellent Book>, ...]>

# Multiple OR conditions
# Explanation: Gets books from USA, UK, or Canada authors
# SQL: SELECT * FROM book JOIN author ON book.author_id = author.id
#      WHERE author.country IN ('USA', 'UK', 'Canada');
books_by_country = Book.objects.filter(
    Q(author__country='USA') | Q(author__country='UK') | Q(author__country='Canada')
)
# Result: <QuerySet [<Book: American Book>, <Book: British Book>, ...]>

# Negation with multiple conditions
# Explanation: Gets books NOT (cheap AND low-rated)
# SQL: SELECT * FROM book WHERE NOT (price < 15 AND rating < 3);
not_cheap_bad = Book.objects.filter(~Q(price__lt=15, rating__lt=3))
# Result: <QuerySet [<Book: Quality Book>, ...]>

# Dynamic Q object building
# Explanation: Dynamically builds query based on conditions
search_terms = ['Django', 'Python', 'Web']
q_objects = Q()
for term in search_terms:
    q_objects |= Q(title__icontains=term)

dynamic_search = Book.objects.filter(q_objects)
# SQL: SELECT * FROM book WHERE title ILIKE '%Django%' OR title ILIKE '%Python%' OR title ILIKE '%Web%';
# Result: <QuerySet [<Book: Django Guide>, <Book: Python Basics>, <Book: Web Development>, ...]>
```

---

## F Expressions

```python
from django.db.models import F

# Compare two fields
# Explanation: Gets books where price is less than twice the rating
# SQL: SELECT * FROM book WHERE price < (rating * 2);
value_books = Book.objects.filter(price__lt=F('rating') * 2)
# Result: <QuerySet [<Book: Great Deal Book>, ...]>

# Update using F expression
# Explanation: Increases all book prices by 10% atomically
# SQL: UPDATE book SET price = price * 1.10;
Book.objects.all().update(price=F('price') * 1.10)
# Result: 150 (number of rows updated)

# Arithmetic operations
# Explanation: Gets books where pages / 10 > price
# SQL: SELECT * FROM book WHERE (pages / 10) > price;
page_value = Book.objects.filter(F('pages') / 10 > F('price'))
# Result: <QuerySet [<Book: Long Cheap Book>, ...]>

# Cross-relation F expression
# Explanation: Gets books cheaper than their author's birth year - 1900
# SQL: SELECT * FROM book JOIN author ON book.author_id = author.id
#      WHERE book.price < (EXTRACT(YEAR FROM author.birth_date) - 1900);
birth_year_price = Book.objects.filter(
    price__lt=F('author__birth_date__year') - 1900
)
# Result: <QuerySet [<Book: Old Author Book>, ...]>

# Annotate with F expression
# Explanation: Calculates price per page for each book
# SQL: SELECT *, (price / pages) as price_per_page FROM book;
books_price_per_page = Book.objects.annotate(
    price_per_page=F('price') / F('pages')
)
# Result: <QuerySet [<Book: Book1 (price_per_page=0.05)>, ...]>
# Access: books_price_per_page[0].price_per_page → Decimal('0.05')

# Combining F with aggregation
# Explanation: Sum of (price * pages) for all books
# SQL: SELECT SUM(price * pages) as total FROM book;
total_page_value = Book.objects.aggregate(
    total=Sum(F('price') * F('pages'))
)
# Result: {'total': Decimal('125000.00')}
```

---

## Case/When Expressions

```python
from django.db.models import Case, When, Value, CharField, IntegerField

# Simple case statement
# Explanation: Categorizes books by price into 'cheap', 'medium', 'expensive'
# SQL: SELECT *, CASE 
#        WHEN price < 20 THEN 'cheap'
#        WHEN price < 40 THEN 'medium'
#        ELSE 'expensive'
#      END as price_category FROM book;
books_with_category = Book.objects.annotate(
    price_category=Case(
        When(price__lt=20, then=Value('cheap')),
        When(price__lt=40, then=Value('medium')),
        default=Value('expensive'),
        output_field=CharField(),
    )
)
# Result: <QuerySet [<Book: Django (price_category='medium')>, ...]>
# Access: books_with_category[0].price_category → 'medium'

# Case with Q objects
# Explanation: Determines book difficulty based on pages and rating
# SQL: SELECT *, CASE
#        WHEN (pages > 500 AND rating > 4) THEN 'advanced'
#        WHEN pages > 300 THEN 'intermediate'
#        ELSE 'beginner'
#      END as difficulty FROM book;
books_difficulty = Book.objects.annotate(
    difficulty=Case(
        When(Q(pages__gt=500) & Q(rating__gt=4), then=Value('advanced')),
        When(pages__gt=300, then=Value('intermediate')),
        default=Value('beginner'),
        output_field=CharField(),
    )
)
# Result: <QuerySet [<Book: Advanced Django (difficulty='advanced')>, ...]>
# Access: books_difficulty[0].difficulty → 'advanced'

# Conditional aggregation
# Explanation: Counts books in different price ranges
# SQL: SELECT 
#        SUM(CASE WHEN price < 20 THEN 1 ELSE 0 END) as cheap_count,
#        SUM(CASE WHEN price >= 20 AND price < 40 THEN 1 ELSE 0 END) as medium_count,
#        SUM(CASE WHEN price >= 40 THEN 1 ELSE 0 END) as expensive_count
#      FROM book;
price_distribution = Book.objects.aggregate(
    cheap_count=Count(Case(When(price__lt=20, then=1))),
    medium_count=Count(Case(When(price__range=(20, 40), then=1))),
    expensive_count=Count(Case(When(price__gte=40, then=1)))
)
# Result: {'cheap_count': 45, 'medium_count': 75, 'expensive_count': 30}

# Case with F expression
# Explanation: Creates discount based on page count
# SQL: SELECT *, CASE
#        WHEN pages > 500 THEN price * 0.8
#        WHEN pages > 300 THEN price * 0.9
#        ELSE price
#      END as discounted_price FROM book;
books_with_discount = Book.objects.annotate(
    discounted_price=Case(
        When(pages__gt=500, then=F('price') * 0.8),
        When(pages__gt=300, then=F('price') * 0.9),
        default=F('price'),
        output_field=DecimalField(),
    )
)
# Result: <QuerySet [<Book: Long Book (discounted_price=24.00)>, ...]>
# Access: books_with_discount[0].discounted_price → Decimal('24.00')

# Update with Case
# Explanation: Updates rating based on review count
# SQL: UPDATE book SET rating = CASE
#        WHEN (SELECT COUNT(*) FROM review WHERE review.book_id = book.id) > 10 THEN 5.0
#        WHEN (SELECT COUNT(*) FROM review WHERE review.book_id = book.id) > 5 THEN 4.0
#        ELSE 3.0
#      END;
Book.objects.update(
    rating=Case(
        When(reviews__count__gt=10, then=Value(5.0)),
        When(reviews__count__gt=5, then=Value(4.0)),
        default=Value(3.0),
        output_field=DecimalField(),
    )
)
# Result: 150 (rows updated)
```

---

## Subqueries and OuterRef

```python
from django.db.models import Subquery, OuterRef, Exists

# Subquery for latest review date
# Explanation: Annotates each book with its most recent review date
# SQL: SELECT book.*, 
#      (SELECT MAX(created_at) FROM review WHERE review.book_id = book.id) as latest_review
#      FROM book;
latest_review_subquery = Review.objects.filter(
    book=OuterRef('pk')
).order_by('-created_at').values('created_at')[:1]

books_latest_review = Book.objects.annotate(
    latest_review=Subquery(latest_review_subquery)
)
# Result: <QuerySet [<Book: Django (latest_review=datetime(2024, 11, 1))>, ...]>
# Access: books_latest_review[0].latest_review → datetime(2024, 11, 1, 10, 30)

# Subquery for author's average book price
# Explanation: Shows each book with its author's average book price
# SQL: SELECT book.*,
#      (SELECT AVG(price) FROM book b WHERE b.author_id = book.author_id) as author_avg_price
#      FROM book;
author_avg_subquery = Book.objects.filter(
    author=OuterRef('author')
).values('author').annotate(avg_price=Avg('price')).values('avg_price')[:1]

books_with_author_avg = Book.objects.annotate(
    author_avg_price=Subquery(author_avg_subquery)
)
# Result: <QuerySet [<Book: Django (author_avg_price=28.50)>, ...]>
# Access: books_with_author_avg[0].author_avg_price → Decimal('28.50')

# Exists subquery
# Explanation: Filters books that have at least one review
# SQL: SELECT * FROM book WHERE EXISTS 
#      (SELECT 1 FROM review WHERE review.book_id = book.id);
has_reviews = Book.objects.filter(
    Exists(Review.objects.filter(book=OuterRef('pk')))
)
# Result: <QuerySet [<Book: Popular Book>, <Book: Reviewed Book>, ...]>

# Negated Exists
# Explanation: Filters books with NO reviews
# SQL: SELECT * FROM book WHERE NOT EXISTS
#      (SELECT 1 FROM review WHERE review.book_id = book.id);
no_reviews = Book.objects.filter(
    ~Exists(Review.objects.filter(book=OuterRef('pk')))
)
# Result: <QuerySet [<Book: New Book>, <Book: Unreviewed Book>, ...]>

# Complex subquery with aggregation
# Explanation: Gets authors whose average book price is above overall average
# SQL: SELECT * FROM author WHERE 
#      (SELECT AVG(price) FROM book WHERE book.author_id = author.id) > 
#      (SELECT AVG(price) FROM book);
overall_avg = Book.objects.aggregate(avg=Avg('price'))['avg']
author_book_avg = Book.objects.filter(
    author=OuterRef('pk')
).values('author').annotate(avg_price=Avg('price')).values('avg_price')[:1]

expensive_authors = Author.objects.annotate(
    avg_book_price=Subquery(author_book_avg)
).filter(avg_book_price__gt=overall_avg)
# Result: <QuerySet [<Author: Premium Author 1>, <Author: Premium Author 2>, ...]>

# Subquery in ordering
# Explanation: Orders books by their review count
# SQL: SELECT * FROM book ORDER BY 
#      (SELECT COUNT(*) FROM review WHERE review.book_id = book.id) DESC;
review_count_subquery = Review.objects.filter(
    book=OuterRef('pk')
).values('book').annotate(count=Count('id')).values('count')[:1]

books_by_review_count = Book.objects.annotate(
    review_count=Subquery(review_count_subquery)
).order_by('-review_count')
# Result: <QuerySet [<Book: Most Reviewed (review_count=50)>, <Book: Popular (review_count=35)>, ...]>
```

---

## Window Functions

```python
from django.db.models import Window, F, RowRange
from django.db.models.functions import RowNumber, Rank, DenseRank, CumeDist, Lead, Lag

# Row number
# Explanation: Assigns a sequential number to each book ordered by price
# SQL: SELECT *, ROW_NUMBER() OVER (ORDER BY price) as row_num FROM book;
books_with_row_num = Book.objects.annotate(
    row_num=Window(
        expression=RowNumber(),
        order_by=F('price').asc()
    )
)
# Result: <QuerySet [<Book: Cheapest (row_num=1)>, <Book: Second (row_num=2)>, ...]>
# Access: books_with_row_num[0].row_num → 1

# Rank with partition
# Explanation: Ranks books by price within each author
# SQL: SELECT *, RANK() OVER (PARTITION BY author_id ORDER BY price DESC) as price_rank
#      FROM book;
books_ranked_by_author = Book.objects.annotate(
    price_rank=Window(
        expression=Rank(),
        partition_by=[F('author')],
        order_by=F('price').desc()
    )
)
# Result: <QuerySet [<Book: Author1 Expensive (price_rank=1)>, <Book: Author1 Medium (price_rank=2)>, ...]>
# Access: books_ranked_by_author[0].price_rank → 1

# Dense rank
# Explanation: Like Rank but without gaps in ranking
# SQL: SELECT *, DENSE_RANK() OVER (ORDER BY rating DESC) as rating_rank FROM book;
books_dense_rank = Book.objects.annotate(
    rating_rank=Window(
        expression=DenseRank(),
        order_by=F('rating').desc()
    )
)
# Result: <QuerySet [<Book: Best (rating_rank=1)>, <Book: Also Best (rating_rank=1)>, <Book: Second (rating_rank=2)>, ...]>
# Access: books_dense_rank[0].rating_rank → 1

# Running total
# Explanation: Calculates cumulative sum of prices ordered by published date
# SQL: SELECT *, SUM(price) OVER (ORDER BY published_date 
#      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) as running_total FROM book;
books_running_total = Book.objects.annotate(
    running_total=Window(
        expression=Sum('price'),
        order_by=F('published_date').asc(),
        frame=RowRange(start=None, end=0)
    )
)
# Result: <QuerySet [<Book: First (running_total=19.99)>, <Book: Second (running_total=44.98)>, ...]>
# Access: books_running_total[0].running_total → Decimal('19.99')

# Moving average
# Explanation: Calculates average price of current row and 2 preceding rows
# SQL: SELECT *, AVG(price) OVER (ORDER BY published_date 
#      ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) as moving_avg FROM book;
books_moving_avg = Book.objects.annotate(
    moving_avg=Window(
        expression=Avg('price'),
        order_by=F('published_date').asc(),
        frame=RowRange(start=-2, end=0)
    )
)
# Result: <QuerySet [<Book: Book1 (moving_avg=19.99)>, <Book: Book2 (moving_avg=22.49)>, ...]>
# Access: books_moving_avg[0].moving_avg → Decimal('19.99')

# Lead - next value
# Explanation: Shows each book's price and the next book's price
# SQL: SELECT *, LEAD(price, 1) OVER (ORDER BY published_date) as next_price FROM book;
books_with_next_price = Book.objects.annotate(
    next_price=Window(
        expression=Lead('price', offset=1),
        order_by=F('published_date').asc()
    )
)
# Result: <QuerySet [<Book: Book1 (next_price=24.99)>, <Book: Book2 (next_price=29.99)>, ...]>
# Access: books_with_next_price[0].next_price → Decimal('24.99')

# Lag - previous value
# Explanation: Shows each book's price and the previous book's price
# SQL: SELECT *, LAG(price, 1) OVER (ORDER BY published_date) as prev_price FROM book;
books_with_prev_price = Book.objects.annotate(
    prev_price=Window(
        expression=Lag('price', offset=1),
        order_by=F('published_date').asc()
    )
)
# Result: <QuerySet [<Book: Book1 (prev_price=None)>, <Book: Book2 (prev_price=19.99)>, ...]>
# Access: books_with_prev_price[1].prev_price → Decimal('19.99')

# Percentile rank
# Explanation: Calculates percentile rank of each book by price
# SQL: SELECT *, CUME_DIST() OVER (ORDER BY price) as percentile FROM book;
books_percentile = Book.objects.annotate(
    percentile=Window(
        expression=CumeDist(),
        order_by=F('price').asc()
    )
)
# Result: <QuerySet [<Book: Cheap (percentile=0.1)>, <Book: Medium (percentile=0.5)>, ...]>
# Access: books_percentile[0].percentile → 0.1
```

---

## Prefetch Related

```python
from django.db.models import Prefetch

# Simple prefetch_related
# Explanation: Fetches all books with their authors in 2 queries (avoids N+1)
# SQL Query 1: SELECT * FROM book;
# SQL Query 2: SELECT * FROM author WHERE id IN (1, 2, 3, ...);
books_with_authors = Book.objects.prefetch_related('author')
# Result: <QuerySet [<Book: Django>, <Book: Python>, ...]>
# Access: books_with_authors[0].author.name → 'John Doe' (no extra query)

# Multiple prefetch
# Explanation: Fetches books with authors and publishers (3 queries total)
# SQL Query 1: SELECT * FROM book;
# SQL Query 2: SELECT * FROM author WHERE id IN (...);
# SQL Query 3: SELECT * FROM publisher WHERE id IN (...);
books_full = Book.objects.prefetch_related('author', 'publisher')
# Result: <QuerySet [<Book: Django>, ...]>
# Access: books_full[0].author.name, books_full[0].publisher.name (no extra queries)

# Nested prefetch
# Explanation: Fetches authors with their books and each book's reviews
# SQL Query 1: SELECT * FROM author;
# SQL Query 2: SELECT * FROM book WHERE author_id IN (...);
# SQL Query 3: SELECT * FROM review WHERE book_id IN (...);
authors_books_reviews = Author.objects.prefetch_related('books__reviews')
# Result: <QuerySet [<Author: John>, <Author: Jane>, ...]>
# Access: authors_books_reviews[0].books.all()[0].reviews.all() (no extra queries)

# Custom Prefetch with filtering
# Explanation: Fetches books with only high-rated reviews (rating >= 4)
# SQL Query 1: SELECT * FROM book;
# SQL Query 2: SELECT * FROM review WHERE book_id IN (...) AND rating >= 4;
high_rated_reviews = Prefetch(
    'reviews',
    queryset=Review.objects.filter(rating__gte=4),
    to_attr='high_reviews'
)
books_with_high_reviews = Book.objects.prefetch_related(high_rated_reviews)
# Result: <QuerySet [<Book: Django>, ...]>
# Access: books_with_high_reviews[0].high_reviews → [<Review: Great!>, <Review: Excellent!>]

# Prefetch with select_related
# Explanation: Combines prefetch (many) and select (one) for optimization
# SQL Query 1: SELECT * FROM book JOIN author ON book.author_id = author.id;
# SQL Query 2: SELECT * FROM review WHERE book_id IN (...);
books_optimized = Book.objects.select_related('author').prefetch_related('reviews')
# Result: <QuerySet [<Book: Django>, ...]>
# Access: Efficiently access book.author.name and book.reviews.all()

# Complex prefetch with annotation
# Explanation: Prefetches reviews with their book titles
# SQL Query 1: SELECT * FROM book;
# SQL Query 2: SELECT review.*, book.title FROM review 
#              JOIN book ON review.book_id = book.id WHERE book_id IN (...);
annotated_reviews = Prefetch(
    'reviews',
    queryset=Review.objects.select_related('book').annotate(
        book_title=F('book__title')
    ),
    to_attr='annotated_reviews'
)
books_with_annotated = Book.objects.prefetch_related(annotated_reviews)
# Result: <QuerySet [<Book: Django>, ...]>
# Access: books_with_annotated[0].annotated_reviews[0].book_title

# Prefetch many-to-many
# Explanation: Fetches orders with their books
# SQL Query 1: SELECT * FROM "order";
# SQL Query 2: SELECT * FROM order_books WHERE order_id IN (...);
# SQL Query 3: SELECT * FROM book WHERE id IN (...);
orders_with_books = Order.objects.prefetch_related('books')
# Result: <QuerySet [<Order: Order #1>, <Order: Order #2>, ...]>
# Access: orders_with_books[0].books.all() (no extra queries)

# prefetch_related_objects function
# Explanation: Prefetches related objects on already-fetched querysets
# Useful when you have objects but need to prefetch relations
from django.db.models import prefetch_related_objects

books = list(Book.objects.all()[:10])  # Already evaluated
prefetch_related_objects(books, 'author', 'reviews')
# Result: books list now has prefetched author and reviews
# Access: books[0].author.name, books[0].reviews.all() (no extra queries)
```

---

## Advanced Examples

### 1. Complex Join with Multiple Conditions

```python
from django.db.models import Q, F, OuterRef, Exists

# Explanation: Books with same-country authors who have avg rating > 4
# SQL: SELECT DISTINCT book.* FROM book
#      JOIN author ON book.author_id = author.id
#      WHERE author.country IN (
#        SELECT author2.country FROM author author2
#        JOIN book book2 ON author2.id = book2.author_id
#        GROUP BY author2.country
#        HAVING AVG(book2.rating) > 4
#      );

high_rated_country_subquery = Book.objects.filter(
    author__country=OuterRef('author__country')
).values('author__country').annotate(
    avg_rating=Avg('rating')
).filter(avg_rating__gt=4).values('author__country')

books_from_good_countries = Book.objects.filter(
    Exists(high_rated_country_subquery)
).distinct()
# Result: <QuerySet [<Book: UK Book>, <Book: USA Book>, ...]>
```

### 2. Recursive-style Query (self-referencing)

```python
# Explanation: Find all authors who have written books similar to a specific author
# SQL: Complex multi-step query finding authors with overlapping genres

target_author_books = Book.objects.filter(author_id=1).values_list('id', flat=True)

similar_books = Book.objects.filter(
    metadata__genre__in=Book.objects.filter(
        id__in=target_author_books
    ).values_list('metadata__genre', flat=True)
).exclude(author_id=1)

similar_authors = Author.objects.filter(
    books__in=similar_books
).distinct()
# Result: <QuerySet [<Author: Similar Author 1>, <Author: Similar Author 2>, ...]>
```

### 3. Conditional Aggregation by Group

```python
# Explanation: Count books by price range for each author
# SQL: SELECT author_id, 
#        SUM(CASE WHEN price < 20 THEN 1 ELSE 0 END) as cheap,
#        SUM(CASE WHEN price BETWEEN 20 AND 40 THEN 1 ELSE 0 END) as medium,
#        SUM(CASE WHEN price > 40 THEN 1 ELSE 0 END) as expensive
#      FROM book GROUP BY author_id;

authors_with_price_distribution = Author.objects.annotate(
    cheap_books=Count(Case(When(books__price__lt=20, then=1))),
    medium_books=Count(Case(When(books__price__range=(20, 40), then=1))),
    expensive_books=Count(Case(When(books__price__gt=40, then=1)))
)
# Result: <QuerySet [<Author: John (cheap_books=3, medium_books=5, expensive_books=2)>, ...]>
# Access: authors_with_price_distribution[0].cheap_books → 3
```

### 4. Top N per Group

```python
# Explanation: Get top 3 most expensive books for each author
# SQL: SELECT * FROM (
#        SELECT *, ROW_NUMBER() OVER (PARTITION BY author_id ORDER BY price DESC) as rn
#        FROM book
#      ) WHERE rn <= 3;

from django.db.models.functions import RowNumber

top_books_per_author = Book.objects.annotate(
    rank=Window(
        expression=RowNumber(),
        partition_by=[F('author')],
        order_by=F('price').desc()
    )
).filter(rank__lte=3)
# Result: <QuerySet [<Book: Author1 Book1 (rank=1)>, <Book: Author1 Book2 (rank=2)>, ...]>
```

### 5. Date-based Analytics

```python
from django.db.models.functions import TruncMonth, TruncYear, ExtractYear

# Explanation: Books published per month with running total
# SQL: SELECT DATE_TRUNC('month', published_date) as month,
#        COUNT(*) as count,
#        SUM(COUNT(*)) OVER (ORDER BY DATE_TRUNC('month', published_date)) as cumulative
#      FROM book GROUP BY DATE_TRUNC('month', published_date);

books_by_month = Book.objects.annotate(
    month=TruncMonth('published_date')
).values('month').annotate(
    count=Count('id')
).annotate(
    cumulative=Window(
        expression=Sum('count'),
        order_by=F('month').asc(),
        frame=RowRange(start=None, end=0)
    )
).order_by('month')
# Result: <QuerySet [
#   {'month': datetime(2023, 1, 1), 'count': 15, 'cumulative': 15},
#   {'month': datetime(2023, 2, 1), 'count': 12, 'cumulative': 27},
#   ...
# ]>
```

### 6. JSON Field Queries

```python
# Explanation: Query books by JSON metadata field
# SQL: SELECT * FROM book WHERE metadata->>'genre' = 'Science Fiction';
scifi_books = Book.objects.filter(metadata__genre='Science Fiction')
# Result: <QuerySet [<Book: Sci-Fi Book 1>, <Book: Sci-Fi Book 2>, ...]>

# Explanation: Books with specific tag in JSON array
# SQL: SELECT * FROM book WHERE metadata->'tags' ? 'bestseller';
bestsellers = Book.objects.filter(metadata__tags__contains=['bestseller'])
# Result: <QuerySet [<Book: Bestseller 1>, ...]>

# Explanation: Annotate with JSON field value
# SQL: SELECT *, metadata->>'genre' as genre FROM book;
books_with_genre = Book.objects.annotate(
    genre=F('metadata__genre')
)
# Result: <QuerySet [<Book: Book1 (genre='Fiction')>, ...]>
# Access: books_with_genre[0].genre → 'Fiction'
```

### 7. Union, Intersection, Difference

```python
# Union: Combine two querysets
# Explanation: All books either < $15 or > $50
# SQL: SELECT * FROM book WHERE price < 15
#      UNION
#      SELECT * FROM book WHERE price > 50;
cheap = Book.objects.filter(price__lt=15)
expensive = Book.objects.filter(price__gt=50)
extreme_prices = cheap.union(expensive)
# Result: <QuerySet [<Book: Very Cheap>, <Book: Very Expensive>, ...]>

# Intersection: Common books in both querysets
# Explanation: Books that are both highly rated AND have many reviews
# SQL: SELECT * FROM book WHERE rating > 4.5
#      INTERSECT
#      SELECT * FROM book WHERE (SELECT COUNT(*) FROM review WHERE book_id = book.id) > 10;
highly_rated = Book.objects.filter(rating__gt=4.5)
many_reviews = Book.objects.annotate(
    review_count=Count('reviews')
).filter(review_count__gt=10)
popular_quality = highly_rated.intersection(many_reviews)
# Result: <QuerySet [<Book: Popular and Great>, ...]>

# Difference: Books in first queryset but not second
# Explanation: In-stock books that have never been ordered
# SQL: SELECT * FROM book WHERE in_stock = TRUE
#      EXCEPT
#      SELECT book.* FROM book JOIN order_books ON book.id = order_books.book_id;
in_stock = Book.objects.filter(in_stock=True)
ordered = Book.objects.filter(orders__isnull=False)
never_ordered = in_stock.difference(ordered)
# Result: <QuerySet [<Book: New Stock>, <Book: Unpopular Book>, ...]>
```

### 8. FilteredRelation

```python
from django.db.models import FilteredRelation

# Explanation: Efficiently filter through relationship
# SQL: SELECT book.*, COUNT(review_filtered.id) as high_review_count
#      FROM book
#      LEFT JOIN review review_filtered ON (book.id = review_filtered.book_id AND review_filtered.rating >= 4)
#      GROUP BY book.id;

books_with_high_reviews = Book.objects.annotate(
    high_reviews=FilteredRelation(
        'reviews',
        condition=Q(reviews__rating__gte=4)
    )
).annotate(
    high_review_count=Count('high_reviews')
)
# Result: <QuerySet [<Book: Django (high_review_count=15)>, ...]>
# Access: books_with_high_reviews[0].high_review_count → 15
```

### 9. Raw SQL with RawSQL

```python
from django.db.models import RawSQL

# Explanation: Use raw SQL in query for complex calculations
# SQL: SELECT *, (price * 0.9 - 5) as discounted FROM book;
books_with_custom_calc = Book.objects.annotate(
    custom_discount=RawSQL("(price * 0.9 - 5)", [])
)
# Result: <QuerySet [<Book: Book1 (custom_discount=13.99)>, ...]>
# Access: books_with_custom_calc[0].custom_discount → 13.99
```

### 10. Bulk Operations

```python
# Bulk create
# Explanation: Efficiently creates multiple books in one query
# SQL: INSERT INTO book (title, author_id, price, ...) VALUES 
#      ('Book1', 1, 19.99, ...), ('Book2', 1, 24.99, ...), ...;
books_to_create = [
    Book(title=f'Book {i}', author_id=1, price=19.99, pages=200, 
         published_date='2024-01-01', in_stock=True)
    for i in range(100)
]
Book.objects.bulk_create(books_to_create)
# Result: [<Book: Book 0>, <Book: Book 1>, ..., <Book: Book 99>]

# Bulk update
# Explanation: Updates multiple books efficiently
# SQL: Multiple UPDATE statements or one complex UPDATE
books = Book.objects.filter(author_id=1)
for book in books:
    book.price *= 1.1
Book.objects.bulk_update(books, ['price'])
# Result: 50 (number of updated books)

# Update or Create
# Explanation: Updates if exists, creates if not
# SQL: SELECT then UPDATE or INSERT
book, created = Book.objects.update_or_create(
    title='Django Guide',
    defaults={'price': 29.99, 'pages': 350, 'author_id': 1}
)
# Result: (<Book: Django Guide>, False) if updated, True if created

# Get or Create
# Explanation: Gets existing or creates new
# SQL: SELECT then INSERT if not found
author, created = Author.objects.get_or_create(
    email='john@example.com',
    defaults={'name': 'John Doe', 'country': 'USA', 'birth_date': '1980-01-01'}
)
# Result: (<Author: John Doe>, True) if created, False if already existed
```

---

## Query Optimization Tips

### 1. Select Related (for ForeignKey, OneToOne)
```python
# Bad: N+1 queries
# For each book, Django makes a separate query to fetch the author
books = Book.objects.all()
for book in books:
    print(book.author.name)  # New query each time!
# Total queries: 1 + 150 = 151 queries

# Good: 1 query with JOIN
# SQL: SELECT * FROM book JOIN author ON book.author_id = author.id;
books = Book.objects.select_related('author')
for book in books:
    print(book.author.name)  # No additional query!
# Total queries: 1 query
```

### 2. Only/Defer
```python
# Only specific fields
# Explanation: Fetches only title and price, not all fields
# SQL: SELECT id, title, price FROM book;
books = Book.objects.only('title', 'price')
# Result: <QuerySet [<Book: Django>, ...]> (lightweight objects)

# Defer specific fields
# Explanation: Fetches all fields EXCEPT metadata
# SQL: SELECT id, title, author_id, price, ... FROM book; (excludes metadata)
books = Book.objects.defer('metadata')
# Result: <QuerySet [<Book: Django>, ...]>
```

### 3. Iterator for Large Querysets
```python
# Explanation: Streams results, doesn't load all into memory
# SQL: Same SELECT but fetches in chunks
for book in Book.objects.iterator(chunk_size=1000):
    process(book)  # Process one at a time
# Memory efficient for large datasets
```

### 4. Values vs Values_list Performance
```python
# Explanation: Faster than full objects when you only need specific fields
# SQL: SELECT title, price FROM book;
book_data = Book.objects.values('title', 'price')  # Returns dicts
# Or
book_data = Book.objects.values_list('title', 'price')  # Returns tuples
# Much faster and memory-efficient than full objects
```

---

## Common Patterns and Idioms

### 1. Get object or return default
```python
# Explanation: Returns default value instead of raising exception
book = Book.objects.filter(id=999).first() or Book(title='Default')
# Result: <Book: Default> if id=999 doesn't exist
```

### 2. Conditional query building
```python
# Explanation: Build query dynamically based on conditions
queryset = Book.objects.all()
if price_min:
    queryset = queryset.filter(price__gte=price_min)
if price_max:
    queryset = queryset.filter(price__lte=price_max)
if author_name:
    queryset = queryset.filter(author__name__icontains=author_name)
# Result: Filtered queryset based on provided parameters
```

### 3. Distinct with specific fields (PostgreSQL)
```python
# Explanation: Gets distinct authors based on country
# SQL: SELECT DISTINCT ON (country) * FROM author ORDER BY country, name;
authors = Author.objects.order_by('country', 'name').distinct('country')
# Result: <QuerySet [<Author: First from USA>, <Author: First from UK>, ...]>
```

---

## Database Functions

```python
from django.db.models.functions import (
    Upper, Lower, Length, Concat, Coalesce, 
    Greatest, Least, Now, Cast
)

# Upper case
# Explanation: Converts title to uppercase
# SQL: SELECT UPPER(title) as upper_title FROM book;
books = Book.objects.annotate(upper_title=Upper('title'))
# Result: <QuerySet [<Book (upper_title='DJANGO BASICS')>, ...]>

# String concatenation
# Explanation: Combines author name and book title
# SQL: SELECT CONCAT(author.name, ' - ', book.title) as full_name FROM book
#      JOIN author ON book.author_id = author.id;
books = Book.objects.select_related('author').annotate(
    full_name=Concat('author__name', Value(' - '), 'title')
)
# Result: <QuerySet [<Book (full_name='John Doe - Django Basics')>, ...]>

# Coalesce (return first non-null)
# Explanation: Returns rating if not null, otherwise 0
# SQL: SELECT COALESCE(rating, 0) as safe_rating FROM book;
books = Book.objects.annotate(
    safe_rating=Coalesce('rating', Value(0))
)
# Result: <QuerySet [<Book (safe_rating=4.5)>, <Book (safe_rating=0.0)>, ...]>

# Length of string
# Explanation: Gets length of title
# SQL: SELECT LENGTH(title) as title_length FROM book;
books = Book.objects.annotate(title_length=Length('title'))
# Result: <QuerySet [<Book (title_length=13)>, ...]>

# Cast field type
# Explanation: Converts price to integer
# SQL: SELECT CAST(price AS INTEGER) as price_int FROM book;
books = Book.objects.annotate(
    price_int=Cast('price', IntegerField())
)
# Result: <QuerySet [<Book (price_int=29)>, ...]>
```

---

---

## Transactions and Atomic Operations

```python
from django.db import transaction

# Atomic decorator
# Explanation: Wraps function in database transaction, rolls back on error
@transaction.atomic
def create_book_with_reviews(book_data, reviews_data):
    book = Book.objects.create(**book_data)
    for review_data in reviews_data:
        Review.objects.create(book=book, **review_data)
    return book
# Result: All operations succeed or all fail together

# Atomic context manager
# Explanation: Transaction block with explicit control
try:
    with transaction.atomic():
        book = Book.objects.create(title='Test', author_id=1, price=19.99)
        book.price = -10  # Invalid operation
        book.save()
except Exception as e:
    # Transaction rolled back automatically
    print(f"Error: {e}")
# Result: No changes to database if any operation fails

# Savepoint
# Explanation: Create checkpoint within transaction for partial rollback
with transaction.atomic():
    book1 = Book.objects.create(title='Book 1', author_id=1, price=19.99)
    
    sid = transaction.savepoint()  # Create savepoint
    try:
        book2 = Book.objects.create(title='Book 2', author_id=999, price=24.99)
    except:
        transaction.savepoint_rollback(sid)  # Rollback to savepoint
    else:
        transaction.savepoint_commit(sid)  # Commit savepoint
    
    book3 = Book.objects.create(title='Book 3', author_id=1, price=29.99)
# Result: book1 and book3 created, book2 rolled back

# Select for update (row locking)
# Explanation: Locks rows until transaction ends, prevents concurrent modifications
# SQL: SELECT * FROM book WHERE id = 1 FOR UPDATE;
with transaction.atomic():
    book = Book.objects.select_for_update().get(id=1)
    book.price += 10
    book.save()
# Result: Other transactions wait until this completes
```

---

## Custom Managers and QuerySets

```python
# Custom QuerySet
# Explanation: Reusable query logic encapsulated in custom methods
class BookQuerySet(models.QuerySet):
    def available(self):
        return self.filter(in_stock=True)
    
    def expensive(self):
        return self.filter(price__gte=30)
    
    def by_author(self, author_name):
        return self.filter(author__name__icontains=author_name)
    
    def bestsellers(self):
        return self.annotate(
            order_count=Count('orders')
        ).filter(order_count__gte=100)

# Custom Manager
# Explanation: Custom manager using custom QuerySet
class BookManager(models.Manager):
    def get_queryset(self):
        return BookQuerySet(self.model, using=self._db)
    
    def available(self):
        return self.get_queryset().available()
    
    def expensive(self):
        return self.get_queryset().expensive()

# Usage in Model
class Book(models.Model):
    # ... fields ...
    objects = BookManager()

# Usage
# Explanation: Chain custom methods for readable queries
available_expensive = Book.objects.available().expensive()
# Result: <QuerySet [<Book: Expensive Available Book>, ...]>

author_bestsellers = Book.objects.by_author('John').bestsellers()
# Result: <QuerySet [<Book: John's Bestseller>, ...]>
```

---

## Aggregation with Filter

```python
from django.db.models import Q, Count, Avg, Sum

# Conditional aggregation with filter
# Explanation: Count only books matching condition
# SQL: SELECT COUNT(*) FILTER (WHERE price > 30) as expensive_count FROM book;
stats = Book.objects.aggregate(
    total_books=Count('id'),
    expensive_books=Count('id', filter=Q(price__gt=30)),
    cheap_books=Count('id', filter=Q(price__lt=20)),
    avg_expensive_price=Avg('price', filter=Q(price__gt=30))
)
# Result: {
#   'total_books': 150,
#   'expensive_books': 45,
#   'cheap_books': 50,
#   'avg_expensive_price': Decimal('42.50')
# }

# Per-group conditional aggregation
# Explanation: Count books by category per author
# SQL: SELECT author_id,
#        COUNT(*) FILTER (WHERE price < 20) as cheap,
#        COUNT(*) FILTER (WHERE price >= 20 AND price < 40) as medium,
#        COUNT(*) FILTER (WHERE price >= 40) as expensive
#      FROM book GROUP BY author_id;
author_stats = Author.objects.annotate(
    cheap_count=Count('books', filter=Q(books__price__lt=20)),
    medium_count=Count('books', filter=Q(books__price__range=(20, 40))),
    expensive_count=Count('books', filter=Q(books__price__gte=40)),
    total_revenue=Sum('books__price')
)
# Result: <QuerySet [<Author: John (cheap_count=3, medium_count=5, expensive_count=2, total_revenue=450.00)>, ...]>
```

---

## Database Functions - Advanced

```python
from django.db.models.functions import (
    Substr, Replace, Trim, LTrim, RTrim, 
    Abs, Ceil, Floor, Round, Power, Sqrt,
    Extract, ExtractYear, ExtractMonth, ExtractDay,
    TruncDate, TruncMonth, TruncYear, TruncQuarter
)

# String functions
# Explanation: Extract substring from title (first 10 characters)
# SQL: SELECT SUBSTR(title, 1, 10) as short_title FROM book;
books = Book.objects.annotate(
    short_title=Substr('title', 1, 10)
)
# Result: <QuerySet [<Book (short_title='Django Bas')>, ...]>

# Replace text
# Explanation: Replace 'Django' with 'Python' in titles
# SQL: SELECT REPLACE(title, 'Django', 'Python') as new_title FROM book;
books = Book.objects.annotate(
    new_title=Replace('title', Value('Django'), Value('Python'))
)
# Result: <QuerySet [<Book (new_title='Python Basics')>, ...]>

# Math functions
# Explanation: Calculate square root of pages
# SQL: SELECT SQRT(pages) as sqrt_pages FROM book;
books = Book.objects.annotate(
    sqrt_pages=Sqrt('pages'),
    rounded_price=Round('price'),
    price_squared=Power('price', 2)
)
# Result: <QuerySet [<Book (sqrt_pages=22.36, rounded_price=30, price_squared=900)>, ...]>

# Date extraction
# Explanation: Extract year, month, day from published_date
# SQL: SELECT EXTRACT(YEAR FROM published_date) as year,
#             EXTRACT(MONTH FROM published_date) as month,
#             EXTRACT(DAY FROM published_date) as day FROM book;
books = Book.objects.annotate(
    pub_year=ExtractYear('published_date'),
    pub_month=ExtractMonth('published_date'),
    pub_day=ExtractDay('published_date')
)
# Result: <QuerySet [<Book (pub_year=2023, pub_month=6, pub_day=15)>, ...]>

# Date truncation
# Explanation: Group books by publication quarter
# SQL: SELECT DATE_TRUNC('quarter', published_date) as quarter, COUNT(*)
#      FROM book GROUP BY DATE_TRUNC('quarter', published_date);
quarterly_stats = Book.objects.annotate(
    quarter=TruncQuarter('published_date')
).values('quarter').annotate(
    count=Count('id'),
    avg_price=Avg('price')
).order_by('quarter')
# Result: <QuerySet [
#   {'quarter': datetime(2023, 1, 1), 'count': 25, 'avg_price': 28.50},
#   {'quarter': datetime(2023, 4, 1), 'count': 30, 'avg_price': 26.75},
#   ...
# ]>
```

---

## Full-Text Search (PostgreSQL)

```python
from django.contrib.postgres.search import (
    SearchVector, SearchQuery, SearchRank, 
    TrigramSimilarity
)

# Basic full-text search (PostgreSQL only)
# Explanation: Search books by title and description using full-text search
# SQL: SELECT *, to_tsvector(title) @@ plainto_tsquery('django web') as match
#      FROM book WHERE to_tsvector(title) @@ plainto_tsquery('django web');
books = Book.objects.annotate(
    search=SearchVector('title')
).filter(search=SearchQuery('django web'))
# Result: <QuerySet [<Book: Django Web Development>, <Book: Web Django>, ...]>

# Search with ranking
# Explanation: Rank search results by relevance
# SQL: SELECT *, ts_rank(to_tsvector(title), plainto_tsquery('python')) as rank
#      FROM book WHERE to_tsvector(title) @@ plainto_tsquery('python')
#      ORDER BY rank DESC;
books = Book.objects.annotate(
    search=SearchVector('title'),
    rank=SearchRank(SearchVector('title'), SearchQuery('python'))
).filter(search=SearchQuery('python')).order_by('-rank')
# Result: <QuerySet [<Book: Python Programming (rank=0.8)>, <Book: Python Guide (rank=0.6)>, ...]>

# Trigram similarity search
# Explanation: Find similar titles using trigram matching
# SQL: SELECT *, similarity(title, 'django') as similarity
#      FROM book WHERE similarity(title, 'django') > 0.3
#      ORDER BY similarity DESC;
books = Book.objects.annotate(
    similarity=TrigramSimilarity('title', 'django')
).filter(similarity__gt=0.3).order_by('-similarity')
# Result: <QuerySet [<Book: Django (similarity=1.0)>, <Book: Djngo (similarity=0.8)>, ...]>
```

---

## Custom Lookups and Transforms

```python
from django.db.models import Lookup, Transform

# Custom lookup
# Explanation: Create custom lookup for "not equal"
class NotEqual(Lookup):
    lookup_name = 'ne'
    
    def as_sql(self, compiler, connection):
        lhs, lhs_params = self.process_lhs(compiler, connection)
        rhs, rhs_params = self.process_rhs(compiler, connection)
        params = lhs_params + rhs_params
        return '%s <> %s' % (lhs, rhs), params

# Register lookup
from django.db.models import Field
Field.register_lookup(NotEqual)

# Usage
# Explanation: Get books not equal to price 29.99
# SQL: SELECT * FROM book WHERE price <> 29.99;
books = Book.objects.filter(price__ne=29.99)
# Result: <QuerySet [<Book: Book1>, <Book: Book2>, ...]> (all except 29.99)

# Custom transform
# Explanation: Create transform to get absolute value
class Absolute(Transform):
    lookup_name = 'abs'
    function = 'ABS'

# Register transform
from django.db.models import IntegerField
IntegerField.register_lookup(Absolute)

# Usage
# SQL: SELECT * FROM book WHERE ABS(pages - 300) < 50;
books = Book.objects.filter(pages__abs__range=(250, 350))
# Result: <QuerySet [<Book: Medium Book>, ...]>
```

---

## Pagination Patterns

```python
from django.core.paginator import Paginator, EmptyPage, PageNotAnInteger

# Standard pagination
# Explanation: Paginate queryset into pages of 25 items
books = Book.objects.all().order_by('title')
paginator = Paginator(books, 25)  # 25 books per page

page_number = 1
page_obj = paginator.get_page(page_number)
# Result: Page object with 25 books

# Access pagination info
print(page_obj.number)           # Current page: 1
print(paginator.num_pages)       # Total pages: 6
print(page_obj.has_next())       # True if more pages exist
print(page_obj.has_previous())   # False for first page
# Result: Pagination metadata

# Cursor-based pagination (efficient for large datasets)
# Explanation: Use cursor instead of offset for better performance
# First page
first_page = Book.objects.order_by('id')[:25]
last_id = first_page.last().id if first_page else 0

# Next page
next_page = Book.objects.filter(id__gt=last_id).order_by('id')[:25]
# Result: Next 25 books without counting all records

# Keyset pagination with multiple fields
# Explanation: Pagination using composite keys for stable ordering
# SQL: SELECT * FROM book 
#      WHERE (published_date, id) > ('2023-01-01', 100)
#      ORDER BY published_date, id LIMIT 25;
last_date = '2023-01-01'
last_id = 100
books = Book.objects.filter(
    Q(published_date__gt=last_date) |
    Q(published_date=last_date, id__gt=last_id)
).order_by('published_date', 'id')[:25]
# Result: Next 25 books with stable ordering
```

---

## Constraints and Validation

```python
from django.db.models import Q, CheckConstraint, UniqueConstraint

# Model with constraints
class Book(models.Model):
    title = CharField(max_length=200)
    price = DecimalField(max_digits=6, decimal_places=2)
    pages = IntegerField()
    
    class Meta:
        constraints = [
            # Check constraint: price must be positive
            CheckConstraint(
                check=Q(price__gte=0),
                name='price_positive'
            ),
            # Check constraint: pages must be reasonable
            CheckConstraint(
                check=Q(pages__gte=10) & Q(pages__lte=10000),
                name='pages_valid_range'
            ),
            # Unique constraint: title and author combination
            UniqueConstraint(
                fields=['title', 'author'],
                name='unique_title_per_author'
            ),
            # Conditional unique constraint
            UniqueConstraint(
                fields=['title'],
                condition=Q(in_stock=True),
                name='unique_title_if_in_stock'
            )
        ]

# Testing constraints
try:
    Book.objects.create(title='Test', price=-10, pages=200)  # Fails price check
except Exception as e:
    print(f"Constraint violation: {e}")
# Result: IntegrityError raised
```

---

## Signal-Based Queries

```python
from django.db.models.signals import pre_save, post_save, pre_delete, post_delete
from django.dispatch import receiver

# Pre-save signal
# Explanation: Automatically update field before saving
@receiver(pre_save, sender=Book)
def update_book_slug(sender, instance, **kwargs):
    if not instance.slug:
        instance.slug = instance.title.lower().replace(' ', '-')

# Post-save signal
# Explanation: Perform actions after object is saved
@receiver(post_save, sender=Book)
def create_default_review(sender, instance, created, **kwargs):
    if created:  # Only for new books
        Review.objects.create(
            book=instance,
            reviewer_name='System',
            rating=0,
            comment='No reviews yet'
        )

# Pre-delete signal with related objects
# Explanation: Log or backup before deletion
@receiver(pre_delete, sender=Author)
def archive_author_books(sender, instance, **kwargs):
    book_count = instance.books.count()
    print(f"Deleting author with {book_count} books")
    # Archive logic here

# Post-delete signal
# Explanation: Cleanup after deletion
@receiver(post_delete, sender=Book)
def cleanup_orphaned_reviews(sender, instance, **kwargs):
    # Reviews are already deleted by CASCADE, but you could:
    # - Update statistics
    # - Clear cache
    # - Notify systems
    pass
```

---

## Query Expressions and Combinable

```python
from django.db.models import ExpressionWrapper, DecimalField, FloatField

# Expression wrapper for complex calculations
# Explanation: Calculate discounted price with proper type handling
# SQL: SELECT *, (price * 0.9 - 5) as final_price FROM book;
books = Book.objects.annotate(
    final_price=ExpressionWrapper(
        F('price') * 0.9 - 5,
        output_field=DecimalField(max_digits=6, decimal_places=2)
    )
)
# Result: <QuerySet [<Book (final_price=22.49)>, ...]>

# Complex mathematical expressions
# Explanation: Calculate value score based on multiple factors
# SQL: SELECT *, ((rating * 10 + pages / 100) / price) as value_score FROM book;
books = Book.objects.annotate(
    value_score=ExpressionWrapper(
        (F('rating') * 10 + F('pages') / 100) / F('price'),
        output_field=FloatField()
    )
).order_by('-value_score')
# Result: <QuerySet [<Book: Best Value (value_score=4.5)>, ...]>

# Conditional expression wrapper
# Explanation: Calculate discount percentage based on conditions
books = Book.objects.annotate(
    discount_percent=ExpressionWrapper(
        Case(
            When(pages__gt=500, then=Value(20)),
            When(pages__gt=300, then=Value(10)),
            default=Value(0)
        ),
        output_field=IntegerField()
    ),
    discounted_price=ExpressionWrapper(
        F('price') * (100 - F('discount_percent')) / 100,
        output_field=DecimalField()
    )
)
# Result: <QuerySet [<Book (discount_percent=20, discounted_price=23.99)>, ...]>
```

---

## End of Guide

This comprehensive guide covers Django ORM queries from fundamental operations to advanced enterprise patterns. The examples demonstrate production-ready code suitable for scalable applications, with emphasis on:

- **Query Optimization**: Efficient database access patterns
- **Type Safety**: Proper field typing and validation
- **Maintainability**: Reusable query logic through custom managers
- **Performance**: Transaction management and bulk operations
- **Scalability**: Pagination and cursor-based iteration

Practice these patterns and combine them to build robust, performant Django applications.
