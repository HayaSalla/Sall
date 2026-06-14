{% extends 'layouts.master' %}

{% block content %}
<div class="container category-page">

    <nav class="breadcrumbs">
        <a href="{{ salla.url.home() }}">الرئيسية</a>
        <span>/</span>
        <span>{{ category.name }}</span>
    </nav>

    <div class="category-header">
        {% if category.image %}
            <img src="{{ category.image }}" alt="{{ category.name }}" class="category-header__img">
        {% endif %}
        <div class="category-header__text">
            <h1>{{ category.name }}</h1>
            {% if category.description %}
                <p>{{ category.description }}</p>
            {% endif %}
        </div>
    </div>

    <div class="category-layout">

        {# ====== الفلاتر الجانبية ====== #}
        <aside class="filters">
            <button class="filters__toggle" data-drawer-toggle="filters-drawer">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M4 6h16M7 12h10M10 18h4" stroke-linecap="round"/></svg>
                الفلاتر
            </button>

            <div class="filters__panel" id="filters-drawer">

                {# فلتر السعر #}
                <div class="filter-group">
                    <h4>السعر</h4>
                    <div class="filter-price">
                        <input type="number" placeholder="من" data-filter="price_min">
                        <input type="number" placeholder="إلى" data-filter="price_max">
                    </div>
                </div>

                {# فلتر المقاس #}
                {% if filters.sizes is defined %}
                <div class="filter-group">
                    <h4>المقاس</h4>
                    <div class="filter-options">
                        {% for size in filters.sizes %}
                            <label class="option-pill">
                                <input type="checkbox" name="size[]" value="{{ size.id }}">
                                <span>{{ size.name }}</span>
                            </label>
                        {% endfor %}
                    </div>
                </div>
                {% endif %}

                {# فلتر اللون #}
                {% if filters.colors is defined %}
                <div class="filter-group">
                    <h4>اللون</h4>
                    <div class="filter-options filter-options--color">
                        {% for color in filters.colors %}
                            <label class="color-swatch">
                                <input type="checkbox" name="color[]" value="{{ color.id }}">
                                <span class="color-swatch__circle" style="background-color: {{ color.hex }};" title="{{ color.name }}"></span>
                            </label>
                        {% endfor %}
                    </div>
                </div>
                {% endif %}

                {# فلتر العلامة التجارية #}
                {% if filters.brands is defined %}
                <div class="filter-group">
                    <h4>العلامة التجارية</h4>
                    <div class="filter-options">
                        {% for brand in filters.brands %}
                            <label class="checkbox-row">
                                <input type="checkbox" name="brand[]" value="{{ brand.id }}">
                                <span>{{ brand.name }}</span>
                            </label>
                        {% endfor %}
                    </div>
                </div>
                {% endif %}

                <button class="btn btn--primary btn--block" data-apply-filters>تطبيق الفلاتر</button>
            </div>
        </aside>

        {# ====== شبكة المنتجات ====== #}
        <div class="category-products">
            <div class="category-products__toolbar">
                <p class="category-products__count">{{ products.total }} منتج</p>
                <select class="sort-select" data-sort>
                    <option value="latest">الأحدث</option>
                    <option value="price_asc">السعر: من الأقل للأعلى</option>
                    <option value="price_desc">السعر: من الأعلى للأقل</option>
                    <option value="best_selling">الأكثر مبيعاً</option>
                </select>
            </div>

            {% if products.items|length > 0 %}
                <div class="products-grid products-grid--{{ theme.settings.general.products_per_row }}">
                    {% for product in products.items %}
                        {% component 'product-card' with { product: product } %}
                    {% endfor %}
                </div>

                {# ====== الترقيم ====== #}
                <div class="pagination">
                    {{ products.links|raw }}
                </div>
            {% else %}
                <div class="empty-state">
                    <p>لا توجد منتجات في هذا التصنيف حالياً</p>
                </div>
            {% endif %}
        </div>
    </div>
</div>
{% endblock %}
