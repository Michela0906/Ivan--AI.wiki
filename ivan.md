_**koden virker ikke, hover virker ikke og underkategorierne dukker hellere ikke op når man hover**_
    

// model.js
class CategoryModel {
    constructor() {
        this.apiUrl = 'https://dummyjson.com/products/categories';
    }

    // Hent kategorier fra DummyJSON API
    async fetchCategories() {
        try {
            const response = await fetch(this.apiUrl);
            const categories = await response.json();
            console.log('Fetched categories:', categories); // Tilføjet for debugging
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

// view.js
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
            let dropdown = element.querySelector('.dropdown');
            if (!dropdown) {
                dropdown = document.createElement('div');
                dropdown.classList.add('dropdown');
                
                subcategories.forEach(subcategory => {
                    const subcategoryElement = document.createElement('div');
                    subcategoryElement.textContent = subcategory;
                    dropdown.appendChild(subcategoryElement);
                });
                
                element.appendChild(dropdown);
            }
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


// controller.js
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
