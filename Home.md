_**Vores produkt er en sektion der indeholder hovedkategorier , og ved hover skal hver kategori vise underkategorier fra DummyJSON apiéts kategori liste.  Koden skal kunne Opdele og sortere kategorier fra DummyJSON i hovedkategorierne Til Mænd, Til Kvinder Og til hjemmet. **_
_**Din kode skal overholde MVC standarden. Koden SKAL laves i js**_
    # - // model.js
class CategoryModel {
    constructor() {
        this.apiUrl = 'https://dummyjson.com/products/categories';
    }

    // Hent kategorier fra DummyJSON API
    async fetchCategories() {
        try {
            const response = await fetch(this.apiUrl);
            const categories = await response.json();
            return categories;
        } catch (error) {
            console.error('Error fetching categories:', error);
            return [];
        }
    }

    // Opdel kategorier i hovedkategorier: Til Mænd, Til Kvinder, Til Hjemmet
    categorize(categories) {
        const menCategories = categories.filter(cat => cat.includes('men'));
        const womenCategories = categories.filter(cat => cat.includes('women'));
        const homeCategories = categories.filter(cat => cat.includes('home') || cat.includes('furniture'));

        return {
            men: menCategories,
            women: womenCategories,
            home: homeCategories
        };
    }
}

export default CategoryModel;




# // view.js


class CategoryView {
    constructor() {
        this.menCategoryElement = document.querySelector('#men-categories');
        this.womenCategoryElement = document.querySelector('#women-categories');
        this.homeCategoryElement = document.querySelector('#home-categories');
    }

    // Render hovedkategorierne og underkategorierne
    renderCategories(categories) {
        this.renderCategory(this.menCategoryElement, categories.men);
        this.renderCategory(this.womenCategoryElement, categories.women);
        this.renderCategory(this.homeCategoryElement, categories.home);
    }

    // Render en specifik hovedkategori med dens underkategorier
    renderCategory(element, subcategories) {
        element.addEventListener('mouseover', () => {
            const dropdown = document.createElement('div');
            dropdown.classList.add('dropdown');

            subcategories.forEach(subcategory => {
                const subcategoryElement = document.createElement('div');
                subcategoryElement.textContent = subcategory;
                dropdown.appendChild(subcategoryElement);
            });

            element.appendChild(dropdown);
        });

        element.addEventListener('mouseleave', () => {
            const dropdown = element.querySelector('.dropdown');
            if (dropdown) {
                dropdown.remove();
            }
        });
    }
}

export default CategoryView;




# // controller.js
import CategoryModel from './model.js';
import CategoryView from './view.js';

class CategoryController {
    constructor() {
        this.model = new CategoryModel();
        this.view = new CategoryView();
    }

    async init() {
        const categories = await this.model.fetchCategories();
        const categorized = this.model.categorize(categories);
        this.view.renderCategories(categorized);
    }
}

export default CategoryController;






# // Style
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kategori Sektion</title>
    <style>
        .category {
            padding: 10px;
            margin: 10px;
            background-color: #f0f0f0;
            cursor: pointer;
            display: inline-block;
        }
        .dropdown {
            position: absolute;
            background-color: white;
            border: 1px solid #ccc;
            padding: 10px;
            z-index: 100;
        }
        .dropdown div {
            padding: 5px;
        }
    </style>
</head>
<body>
    <div class="category" id="men-categories">Til Mænd</div>
    <div class="category" id="women-categories">Til Kvinder</div>
    <div class="category" id="home-categories">Til Hjemmet</div>

    <script type="module">
        import CategoryController from './controller.js';
        
        const controller = new CategoryController();
        controller.init();
    </script>
</body>
</html>


