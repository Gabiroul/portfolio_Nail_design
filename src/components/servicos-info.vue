<template>
    <div class="servicos-info">
        <!-- Service Details Modal -->
        <q-dialog v-model="showServiceModal" maximized class="service-modal">
            <q-card class="service-card">
                <!-- Header -->
                <q-card-section class="service-header bg-gradient-rose-pink text-white">
                    <div class="row items-center justify-between">
                        <div>
                            <h3 class="text-3xl font-bold mb-2">{{ selectedService?.name }}</h3>
                            <p class="text-xl opacity-90">{{ selectedService?.description }}</p>
                        </div>
                        <q-btn @click="showServiceModal = false" flat round icon="close" class="text-white" size="lg" />
                    </div>
                </q-card-section>

                <!-- Content -->
                <q-card-section class="service-content">
                    <div class="container max-w-6xl mx-auto" v-if="selectedService">
                        <!-- Service Overview -->
                        <div class="service-overview mb-12">
                            <div class="grid md:grid-cols-2 gap-8 items-center">
                                <!-- Service Image -->
                                <div class="service-image">
                                    <div
                                        class="aspect-square bg-gradient-to-br from-rose-100 to-pink-100 rounded-2xl flex items-center justify-center shadow-xl">
                                        <q-icon :name="selectedService.icon" class="text-rose-400 text-8xl" />
                                    </div>
                                </div>

                                <!-- Service Details -->
                                <div class="service-details">
                                    <div class="price-tag mb-6">
                                        <span class="text-4xl font-bold text-rose-500">{{ selectedService.price
                                            }}</span>
                                    </div>

                                    <div class="service-features mb-8">
                                        <h4 class="text-xl font-bold text-gray-800 mb-4">O que está incluso:</h4>
                                        <ul class="space-y-3">
                                            <li v-for="feature in selectedService.features" :key="feature"
                                                class="flex items-center">
                                                <q-icon name="check_circle" class="text-rose-400 mr-3" size="20px" />
                                                <span class="text-gray-600">{{ feature }}</span>
                                            </li>
                                        </ul>
                                    </div>

                                    <q-btn @click="bookService"
                                        class="bg-gradient-to-r from-rose-500 to-pink-600 text-white px-8 py-3 text-lg font-medium w-full md:w-auto"
                                        no-caps rounded>
                                        <q-icon name="schedule" class="mr-2" />
                                        Agendar Este Serviço
                                    </q-btn>
                                </div>
                            </div>
                        </div>

                        <!-- Service Process -->
                        <div class="service-process mb-12">
                            <h4 class="text-2xl font-bold text-center text-gray-800 mb-8">Como funciona nosso processo
                            </h4>

                            <div class="grid md:grid-cols-4 gap-6">
                                <div v-for="(step, index) in selectedService.process" :key="index"
                                    class="process-step text-center">
                                    <div
                                        class="step-number w-16 h-16 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mx-auto mb-4 text-white font-bold text-xl">
                                        {{ index + 1 }}
                                    </div>
                                    <h5 class="font-bold text-gray-800 mb-2">{{ step.title }}</h5>
                                    <p class="text-gray-600 text-sm">{{ step.description }}</p>
                                </div>
                            </div>
                        </div>

                        <!-- Service Gallery -->
                        <div class="service-gallery mb-12">
                            <h4 class="text-2xl font-bold text-center text-gray-800 mb-8">Galeria de Trabalhos</h4>

                            <div class="grid md:grid-cols-3 gap-6">
                                <div v-for="(image, index) in selectedService.gallery" :key="index"
                                    class="gallery-item aspect-square bg-gradient-to-br from-rose-200 to-pink-200 rounded-2xl flex items-center justify-center shadow-lg hover:shadow-xl transition-all duration-300 cursor-pointer"
                                    @click="openGalleryModal(image)">
                                    <q-icon name="photo_camera" class="text-rose-400 text-4xl" />
                                </div>
                            </div>
                        </div>

                        <!-- Care Instructions -->
                        <div class="care-instructions mb-12">
                            <div
                                class="bg-gradient-to-br from-rose-50 to-pink-50 rounded-2xl p-8 border border-rose-100">
                                <h4 class="text-xl font-bold text-gray-800 mb-6 flex items-center">
                                    <q-icon name="favorite" class="text-rose-500 mr-3" />
                                    Cuidados Recomendados
                                </h4>

                                <div class="grid md:grid-cols-2 gap-6">
                                    <div>
                                        <h5 class="font-medium text-gray-800 mb-3">Antes do procedimento:</h5>
                                        <ul class="space-y-2 text-sm text-gray-600">
                                            <li v-for="before in selectedService.careBefore" :key="before"
                                                class="flex items-start">
                                                <q-icon name="circle" class="text-rose-400 mr-2 mt-1" size="8px" />
                                                {{ before }}
                                            </li>
                                        </ul>
                                    </div>

                                    <div>
                                        <h5 class="font-medium text-gray-800 mb-3">Após o procedimento:</h5>
                                        <ul class="space-y-2 text-sm text-gray-600">
                                            <li v-for="after in selectedService.careAfter" :key="after"
                                                class="flex items-start">
                                                <q-icon name="circle" class="text-rose-400 mr-2 mt-1" size="8px" />
                                                {{ after }}
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Related Services -->
                        <div class="related-services">
                            <h4 class="text-2xl font-bold text-center text-gray-800 mb-8">Serviços Relacionados</h4>

                            <div class="grid md:grid-cols-3 gap-6">
                                <div v-for="service in relatedServices" :key="service.id"
                                    class="related-service bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition-all duration-300 cursor-pointer"
                                    @click="selectService(service)">
                                    <div
                                        class="w-12 h-12 bg-gradient-to-br from-rose-400 to-pink-500 rounded-full flex items-center justify-center mb-4">
                                        <q-icon :name="service.icon" class="text-white text-xl" />
                                    </div>
                                    <h5 class="font-bold text-gray-800 mb-2">{{ service.name }}</h5>
                                    <p class="text-gray-600 text-sm mb-4">{{ service.shortDescription }}</p>
                                    <div class="text-rose-500 font-bold">{{ service.price }}</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </q-card-section>
            </q-card>
        </q-dialog>

        <!-- Gallery Modal -->
        <q-dialog v-model="showGalleryModal">
            <q-card class="gallery-modal-card">
                <q-card-section class="flex justify-between items-center bg-gray-900 text-white">
                    <h3 class="text-xl font-bold">Galeria</h3>
                    <q-btn @click="showGalleryModal = false" flat round icon="close" class="text-white" />
                </q-card-section>

                <q-card-section class="flex items-center justify-center min-h-96">
                    <div
                        class="w-96 h-96 bg-gradient-to-br from-rose-200 to-pink-200 rounded-2xl flex items-center justify-center">
                        <q-icon name="photo_camera" class="text-rose-400 text-6xl" />
                    </div>
                </q-card-section>
            </q-card>
        </q-dialog>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Reactive data
const showServiceModal = ref(false)
const showGalleryModal = ref(false)
const selectedService = ref(null)
const selectedGalleryImage = ref(null)

// Services data
const services = ref([
    {
        id: 1,
        name: 'Manicure Tradicional',
        description: 'Cuidado completo para suas unhas com técnicas tradicionais',
        shortDescription: 'Cuidado tradicional completo',
        price: 'R$ 35',
        icon: 'healing',
        features: [
            'Limpeza e cuidado das cutículas',
            'Modelagem profissional das unhas',
            'Esmalte de qualidade premium',
            'Hidratação das mãos',
            'Finalização com brilho'
        ],
        process: [
            {
                title: 'Preparação',
                description: 'Limpeza e desinfecção das unhas e mãos'
            },
            {
                title: 'Cuidado',
                description: 'Tratamento das cutículas e modelagem'
            },
            {
                title: 'Aplicação',
                description: 'Base, esmalte e top coat profissional'
            },
            {
                title: 'Finalização',
                description: 'Hidratação e acabamento perfeito'
            }
        ],
        gallery: [
            { id: 1, url: '/gallery/manicure1.jpg', alt: 'Manicure tradicional rosa' },
            { id: 2, url: '/gallery/manicure2.jpg', alt: 'Manicure tradicional nude' },
            { id: 3, url: '/gallery/manicure3.jpg', alt: 'Manicure tradicional vermelha' }
        ],
        careBefore: [
            'Evite cortar as cutículas em casa',
            'Mantenha as unhas limpas',
            'Retire esmaltes antigos se possível',
            'Hidrate as mãos regularmente'
        ],
        careAfter: [
            'Evite contato com água por 2h',
            'Use luvas para atividades domésticas',
            'Aplique óleo nas cutículas diariamente',
            'Retorne em 15 dias para manutenção'
        ]
    },
    {
        id: 2,
        name: 'Alongamento Profissional',
        description: 'Alongamento com técnicas avançadas usando gel ou fibra',
        shortDescription: 'Alongamento com gel ou fibra',
        price: 'R$ 80',
        icon: 'extension',
        features: [
            'Técnica avançada de alongamento',
            'Materiais premium importados',
            'Formato personalizado',
            'Resistência superior',
            'Acabamento natural'
        ],
        process: [
            {
                title: 'Preparação',
                description: 'Preparação da unha natural e aplicação de primer'
            },
            {
                title: 'Estruturação',
                description: 'Construção da extensão com material escolhido'
            },
            {
                title: 'Modelagem',
                description: 'Formato personalizado conforme seu gosto'
            },
            {
                title: 'Finalização',
                description: 'Polimento e aplicação de esmalte ou nail art'
            }
        ],
        gallery: [
            { id: 1, url: '/gallery/alongamento1.jpg', alt: 'Alongamento stiletto' },
            { id: 2, url: '/gallery/alongamento2.jpg', alt: 'Alongamento natural' },
            { id: 3, url: '/gallery/alongamento3.jpg', alt: 'Alongamento quadrado' }
        ],
        careBefore: [
            'Não corte as unhas muito curtas',
            'Evite roer as unhas',
            'Mantenha as cutículas hidratadas',
            'Informe sobre alergias'
        ],
        careAfter: [
            'Evite usar as unhas como ferramentas',
            'Use óleo para cutículas diariamente',
            'Proteja as unhas com luvas',
            'Manutenção em 20-25 dias'
        ]
    },
    {
        id: 3,
        name: 'Nail Art Personalizada',
        description: 'Arte exclusiva criada especialmente para você',
        shortDescription: 'Design único e personalizado',
        price: 'R$ 15 - R$ 50',
        icon: 'palette',
        features: [
            'Design exclusivo e personalizado',
            'Técnicas variadas (hand painting, stamping)',
            'Consultoria de design',
            'Materiais de alta qualidade',
            'Fotografia do trabalho finalizado'
        ],
        process: [
            {
                title: 'Consultoria',
                description: 'Discussão sobre seu estilo e preferências'
            },
            {
                title: 'Design',
                description: 'Criação do desenho personalizado'
            },
            {
                title: 'Execução',
                description: 'Aplicação da arte com técnicas especializadas'
            },
            {
                title: 'Proteção',
                description: 'Selagem para maior durabilidade'
            }
        ],
        gallery: [
            { id: 1, url: '/gallery/nailart1.jpg', alt: 'Nail art floral' },
            { id: 2, url: '/gallery/nailart2.jpg', alt: 'Nail art geométrica' },
            { id: 3, url: '/gallery/nailart3.jpg', alt: 'Nail art abstrata' }
        ],
        careBefore: [
            'Traga referências de designs',
            'Considere seu estilo de vida',
            'Informe sobre preferências de cores',
            'Planeje tempo suficiente'
        ],
        careAfter: [
            'Proteja a arte com top coat',
            'Evite produtos químicos agressivos',
            'Use luvas para limpeza',
            'Fotografe para memória'
        ]
    },
    {
        id: 4,
        name: 'Spa para Mãos',
        description: 'Tratamento relaxante e hidratante completo',
        shortDescription: 'Relaxamento e hidratação profunda',
        price: 'R$ 45',
        icon: 'spa',
        features: [
            'Esfoliação com produtos naturais',
            'Massagem relaxante especializada',
            'Hidratação profunda com produtos premium',
            'Tratamento anti-idade',
            'Aromaterapia relaxante'
        ],
        process: [
            {
                title: 'Esfoliação',
                description: 'Remoção de células mortas com esfoliante natural'
            },
            {
                title: 'Massagem',
                description: 'Massagem relaxante com óleos aromáticos'
            },
            {
                title: 'Hidratação',
                description: 'Aplicação de máscaras e cremes nutritivos'
            },
            {
                title: 'Finalização',
                description: 'Manicure completa e aplicação de esmalte'
            }
        ],
        gallery: [
            { id: 1, url: '/gallery/spa1.jpg', alt: 'Spa relaxante' },
            { id: 2, url: '/gallery/spa2.jpg', alt: 'Hidratação profunda' },
            { id: 3, url: '/gallery/spa3.jpg', alt: 'Massagem nas mãos' }
        ],
        careBefore: [
            'Retire anéis e pulseiras',
            'Informe sobre alergias',
            'Relaxe e desconecte-se',
            'Escolha aromas de sua preferência'
        ],
        careAfter: [
            'Mantenha a hidratação em casa',
            'Evite exposição ao sol imediata',
            'Use protetor solar nas mãos',
            'Repita o tratamento mensalmente'
        ]
    }
])

// Computed
const relatedServices = computed(() => {
    if (!selectedService.value) return []
    return services.value.filter(service => service.id !== selectedService.value.id).slice(0, 3)
})

// Methods
function selectService(service) {
    selectedService.value = service
    showServiceModal.value = true
}

function openGalleryModal(image) {
    selectedGalleryImage.value = image
    showGalleryModal.value = true
}

function bookService() {
    const serviceName = selectedService.value.name
    const message = `Olá! Gostaria de agendar um horário para o serviço: ${serviceName}. Pode me ajudar? 💅✨`
    const phone = "5511999999999"
    const url = `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
    window.open(url, '_blank')
}

// Expose methods for parent component
defineExpose({
    selectService,
    showModal: () => { showServiceModal.value = true }
})
</script>

<style scoped>
.servicos-info {
    position: relative;
}

.service-modal .q-dialog__inner {
    padding: 0;
}

.service-card {
    max-height: 100vh;
    overflow-y: auto;
}

.service-header {
    background: linear-gradient(135deg, #f43f5e, #ec4899);
    padding: 2rem;
}

.service-content {
    padding: 2rem;
}

.service-image {
    position: relative;
}

.service-image::before {
    content: '';
    position: absolute;
    top: -10px;
    right: -10px;
    width: 20px;
    height: 20px;
    background: linear-gradient(135deg, #f43f5e, #ec4899);
    border-radius: 50%;
    opacity: 0.7;
}

.service-image::after {
    content: '';
    position: absolute;
    bottom: -15px;
    left: -15px;
    width: 30px;
    height: 30px;
    background: linear-gradient(135deg, #ec4899, #f43f5e);
    border-radius: 50%;
    opacity: 0.5;
}

.price-tag {
    position: relative;
    display: inline-block;
}

.price-tag::after {
    content: '';
    position: absolute;
    bottom: -5px;
    left: 0;
    right: 0;
    height: 3px;
    background: linear-gradient(135deg, #f43f5e, #ec4899);
    border-radius: 2px;
}

.process-step {
    position: relative;
    padding: 1.5rem;
    background: white;
    border-radius: 1rem;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    transition: all 0.3s ease;
}

.process-step:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.12);
}

.step-number {
    box-shadow: 0 4px 12px rgba(244, 63, 94, 0.3);
}

.gallery-item {
    position: relative;
    overflow: hidden;
}

.gallery-item::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.1), transparent);
    transform: translateX(-100%);
    transition: transform 0.5s ease;
}

.gallery-item:hover::before {
    transform: translateX(100%);
}

.care-instructions {
    position: relative;
}

.care-instructions::before {
    content: '💅';
    position: absolute;
    top: -10px;
    right: 20px;
    font-size: 2rem;
    opacity: 0.1;
}

.related-service {
    position: relative;
    overflow: hidden;
}

.related-service::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(244, 63, 94, 0.05), transparent);
    transition: left 0.5s ease;
}

.related-service:hover::before {
    left: 100%;
}

.gallery-modal-card {
    min-width: 400px;
    max-width: 90vw;
}

/* Animations */
.service-overview {
    animation: fadeInUp 0.6s ease forwards;
}

.process-step {
    animation: fadeInUp 0.6s ease forwards;
}

.process-step:nth-child(1) {
    animation-delay: 0.1s;
}

.process-step:nth-child(2) {
    animation-delay: 0.2s;
}

.process-step:nth-child(3) {
    animation-delay: 0.3s;
}

.process-step:nth-child(4) {
    animation-delay: 0.4s;
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .service-header {
        padding: 1.5rem;
    }

    .service-content {
        padding: 1rem;
    }

    .service-overview {
        margin-bottom: 2rem;
    }

    .price-tag {
        text-align: center;
        margin-bottom: 2rem;
    }

    .process-step {
        padding: 1rem;
    }

    .care-instructions {
        padding: 1.5rem;
    }
}

/* Custom scrollbar */
.service-card::-webkit-scrollbar {
    width: 6px;
}

.service-card::-webkit-scrollbar-track {
    background: rgba(0, 0, 0, 0.05);
}

.service-card::-webkit-scrollbar-thumb {
    background: linear-gradient(135deg, #f43f5e, #ec4899);
    border-radius: 3px;
}

.service-card::-webkit-scrollbar-thumb:hover {
    background: linear-gradient(135deg, #e11d48, #db2777);
}

/* Gradient backgrounds */
.bg-gradient-rose-pink {
    background: linear-gradient(135deg, #f43f5e, #ec4899);
}

/* Loading states */
.gallery-item.loading {
    background: linear-gradient(90deg, #f3f4f6, #e5e7eb, #f3f4f6);
    background-size: 200px 100%;
    animation: loading 1.5s ease-in-out infinite;
}

@keyframes loading {
    0% {
        background-position: -200px 0;
    }

    100% {
        background-position: calc(200px + 100%) 0;
    }
}

/* Enhanced hover effects */
.service-card .q-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 8px 25px rgba(244, 63, 94, 0.25);
}

/* Feature list styling */
.service-features ul li {
    padding: 0.5rem 0;
    border-bottom: 1px solid rgba(244, 63, 94, 0.1);
}

.service-features ul li:last-child {
    border-bottom: none;
}
</style>
