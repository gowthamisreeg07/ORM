# Ex02 Django ORM Web Application
## Date: 2-12-2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
'''

admin.py

from django.contrib import admin
from .models import Order


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):

    list_display = (
        'customer_name',
        'customer_phone',
        'restaurant_name',
        'food_item',
        'quantity',
        'total_amount',
        'order_status',
    )

    search_fields = (
        'customer_name',
        'customer_phone',
        'restaurant_name',
        'food_item',
    )

    list_filter = ('order_status', 'restaurant_name')

    list_editable = ('order_status',)

    ordering = ('customer_name',)

    list_per_page = 20

    from django.db import models

models.py

class Order(models.Model):

    STATUS_CHOICES = [
        ('Pending', 'Pending'),
        ('Preparing', 'Preparing'),
        ('Delivered', 'Delivered'),
        ('Cancelled', 'Cancelled'),
    ]

    customer_name = models.CharField(max_length=100)
    customer_phone = models.CharField(max_length=15)
    restaurant_name = models.CharField(max_length=100)
    food_item = models.CharField(max_length=100)
    quantity = models.IntegerField()
    total_amount = models.DecimalField(max_digits=10, decimal_places=2)
    order_status = models.CharField(
        max_length=20,
        choices=STATUS_CHOICES,
        default='Pending'
    )

    def __str__(self):
        return self.customer_name

    class Meta:
        verbose_name_plural = "Orders"


'''

## OUTPUT
<img width="1871" height="1005" alt="Screenshot 2026-11-30 142715" src="https://github.com/user-attachments/assets/e3bea375-d3d7-4a54-8b1c-cbf9b1e33698" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
