<template>
    <div class="contact-component">
        <!-- Floating Contact Button -->
        <div class="floating-contact">
            <q-btn @click="showContactDialog = true" fab color="primary" icon="chat" class="floating-btn animate-pulse"
                size="lg" :style="{ background: 'linear-gradient(135deg, #f43f5e, #ec4899)' }">
                <q-tooltip class="bg-gray-800" :delay="300">
                    Fale conosco!
                </q-tooltip>
            </q-btn>
        </div>

        <!-- Contact Dialog -->
        <q-dialog v-model="showContactDialog" maximized class="contact-dialog">
            <q-card class="contact-card">
                <!-- Header -->
                <q-card-section class="contact-header bg-gradient-rose-pink text-white">
                    <div class="row items-center justify-between">
                        <div>
                            <h3 class="text-2xl font-bold mb-2">Entre em Contato</h3>
                            <p class="opacity-90">Escolha a melhor forma de falar conosco</p>
                        </div>
                        <q-btn @click="showContactDialog = false" flat round icon="close" class="text-white"
                            size="md" />
                    </div>
                </q-card-section>

                <!-- Content -->
                <q-card-section class="contact-content">
                    <div class="container max-w-4xl mx-auto">
                        <!-- Contact Options -->
                        <div class="grid md:grid-cols-2 gap-8 mb-12">
                            <!-- WhatsApp -->
                            <div class="contact-option" @click="openWhatsApp">
                                <div class="contact-icon bg-green-500">
                                    <q-icon name="chat" size="2rem" color="white" />
                                </div>
                                <div class="contact-info">
                                    <h4 class="text-xl font-bold text-gray-800 mb-2">WhatsApp</h4>
                                    <p class="text-gray-600 mb-3">
                                        Agendamento rápido e prático. Resposta imediata!
                                    </p>
                                    <div class="contact-details">
                                        <div class="flex items-center mb-2">
                                            <q-icon name="phone" class="text-green-500 mr-2" />
                                            <span class="font-medium">(11) 99999-9999</span>
                                        </div>
                                        <div class="flex items-center">
                                            <q-icon name="schedule" class="text-green-500 mr-2" />
                                            <span class="text-sm text-gray-500">Resposta em até 1 hora</span>
                                        </div>
                                    </div>
                                </div>
                                <q-icon name="arrow_forward" class="text-green-500 text-xl" />
                            </div>

                            <!-- Instagram -->
                            <div class="contact-option" @click="openInstagram">
                                <div class="contact-icon bg-gradient-to-r from-purple-500 to-pink-500">
                                    <q-icon name="camera_alt" size="2rem" color="white" />
                                </div>
                                <div class="contact-info">
                                    <h4 class="text-xl font-bold text-gray-800 mb-2">Instagram</h4>
                                    <p class="text-gray-600 mb-3">
                                        Veja nossos trabalhos e agende via Direct
                                    </p>
                                    <div class="contact-details">
                                        <div class="flex items-center mb-2">
                                            <q-icon name="alternate_email" class="text-purple-500 mr-2" />
                                            <span class="font-medium">@bellanails_oficial</span>
                                        </div>
                                        <div class="flex items-center">
                                            <q-icon name="visibility" class="text-purple-500 mr-2" />
                                            <span class="text-sm text-gray-500">Novos trabalhos diários</span>
                                        </div>
                                    </div>
                                </div>
                                <q-icon name="arrow_forward" class="text-purple-500 text-xl" />
                            </div>
                        </div>

                        <!-- Secondary Contact Methods -->
                        <div class="secondary-contacts">
                            <h4 class="text-lg font-bold text-gray-800 mb-6 text-center">Outras formas de contato</h4>

                            <div class="grid md:grid-cols-3 gap-6">
                                <!-- Phone -->
                                <div class="secondary-option" @click="callPhone">
                                    <div class="secondary-icon bg-blue-500">
                                        <q-icon name="phone" color="white" size="1.5rem" />
                                    </div>
                                    <div class="text-center">
                                        <h5 class="font-medium text-gray-800">Telefone</h5>
                                        <p class="text-sm text-gray-600">(11) 3333-4444</p>
                                    </div>
                                </div>

                                <!-- Email -->
                                <div class="secondary-option" @click="sendEmail">
                                    <div class="secondary-icon bg-red-500">
                                        <q-icon name="email" color="white" size="1.5rem" />
                                    </div>
                                    <div class="text-center">
                                        <h5 class="font-medium text-gray-800">E-mail</h5>
                                        <p class="text-sm text-gray-600">contato@bellanails.com</p>
                                    </div>
                                </div>

                                <!-- TikTok -->
                                <div class="secondary-option" @click="openTikTok">
                                    <div class="secondary-icon bg-black">
                                        <q-icon name="video_call" color="white" size="1.5rem" />
                                    </div>
                                    <div class="text-center">
                                        <h5 class="font-medium text-gray-800">TikTok</h5>
                                        <p class="text-sm text-gray-600">@bellanails_tiktok</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Location & Hours -->
                        <div class="location-hours mt-12 p-8 bg-gradient-to-br from-rose-50 to-pink-50 rounded-2xl">
                            <div class="grid md:grid-cols-2 gap-8">
                                <!-- Location -->
                                <div>
                                    <div class="flex items-center mb-4">
                                        <div
                                            class="w-10 h-10 bg-rose-500 rounded-full flex items-center justify-center mr-3">
                                            <q-icon name="location_on" color="white" />
                                        </div>
                                        <h4 class="text-lg font-bold text-gray-800">Nossa Localização</h4>
                                    </div>
                                    <p class="text-gray-600 mb-2">Rua das Flores, 123 - Centro</p>
                                    <p class="text-gray-600 mb-4">São Paulo, SP - CEP: 01234-567</p>
                                    <q-btn @click="openMaps" outline color="primary"
                                        class="text-rose-500 border-rose-500" no-caps>
                                        <q-icon name="directions" class="mr-2" />
                                        Ver no Mapa
                                    </q-btn>
                                </div>

                                <!-- Hours -->
                                <div>
                                    <div class="flex items-center mb-4">
                                        <div
                                            class="w-10 h-10 bg-rose-500 rounded-full flex items-center justify-center mr-3">
                                            <q-icon name="schedule" color="white" />
                                        </div>
                                        <h4 class="text-lg font-bold text-gray-800">Horários de Funcionamento</h4>
                                    </div>
                                    <div class="space-y-2">
                                        <div class="flex justify-between">
                                            <span class="text-gray-600">Segunda - Sexta:</span>
                                            <span class="font-medium text-gray-800">9h às 18h</span>
                                        </div>
                                        <div class="flex justify-between">
                                            <span class="text-gray-600">Sábado:</span>
                                            <span class="font-medium text-gray-800">8h às 16h</span>
                                        </div>
                                        <div class="flex justify-between">
                                            <span class="text-gray-600">Domingo:</span>
                                            <span class="font-medium text-rose-500">Fechado</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Quick Actions -->
                        <div class="quick-actions mt-8 text-center">
                            <p class="text-gray-600 mb-6">Pronto para transformar suas unhas?</p>
                            <div class="flex flex-col sm:flex-row gap-4 justify-center">
                                <q-btn @click="quickBooking"
                                    class="bg-gradient-to-r from-rose-500 to-pink-600 text-white px-8 py-3 text-lg font-medium"
                                    no-caps rounded>
                                    <q-icon name="schedule" class="mr-2" />
                                    Agendamento Rápido
                                </q-btn>
                                <q-btn @click="viewPortfolio" outline color="primary"
                                    class="text-rose-500 border-rose-500 px-8 py-3 text-lg font-medium" no-caps rounded>
                                    <q-icon name="photo_library" class="mr-2" />
                                    Ver Trabalhos
                                </q-btn>
                            </div>
                        </div>
                    </div>
                </q-card-section>
            </q-card>
        </q-dialog>

        <!-- Success Dialog -->
        <q-dialog v-model="showSuccessDialog" persistent>
            <q-card class="success-card">
                <q-card-section class="text-center p-8">
                    <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <q-icon name="check_circle" size="3rem" color="positive" />
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Redirecionando...</h3>
                    <p class="text-gray-600">Você será direcionada para o {{ currentPlatform }}</p>
                </q-card-section>
            </q-card>
        </q-dialog>
    </div>
</template>

<script setup>
import { ref } from 'vue'

// Reactive data
const showContactDialog = ref(false)
const showSuccessDialog = ref(false)
const currentPlatform = ref('')

// Methods
function openWhatsApp() {
    currentPlatform.value = 'WhatsApp'
    showSuccessDialog.value = true

    setTimeout(() => {
        showSuccessDialog.value = false
        showContactDialog.value = false
        const message = "Olá! Gostaria de agendar um horário para cuidar das minhas unhas. Pode me ajudar? 💅✨"
        const phone = "5511999999999"
        const url = `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
        window.open(url, '_blank')
    }, 1500)
}

function openInstagram() {
    currentPlatform.value = 'Instagram'
    showSuccessDialog.value = true

    setTimeout(() => {
        showSuccessDialog.value = false
        showContactDialog.value = false
        window.open('https://instagram.com/bellanails_oficial', '_blank')
    }, 1500)
}

function callPhone() {
    window.open('tel:+551133334444', '_self')
}

function sendEmail() {
    const subject = 'Agendamento - Bella Nails'
    const body = 'Olá! Gostaria de agendar um horário para cuidar das minhas unhas.\n\nPor favor, entre em contato comigo.\n\nObrigada!'
    window.open(`mailto:contato@bellanails.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`, '_self')
}

function openTikTok() {
    window.open('https://tiktok.com/@bellanails_tiktok', '_blank')
}

function openMaps() {
    const address = 'Rua das Flores, 123 - Centro, São Paulo, SP'
    window.open(`https://maps.google.com/maps?q=${encodeURIComponent(address)}`, '_blank')
}

function quickBooking() {
    openWhatsApp()
}

function viewPortfolio() {
    showContactDialog.value = false
    // Scroll to portfolio section
    document.getElementById('portfolio')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<style scoped>
.contact-component {
    position: relative;
}

.floating-contact {
    position: fixed;
    bottom: 30px;
    right: 30px;
    z-index: 1000;
}

.floating-btn {
    box-shadow: 0 8px 25px rgba(244, 63, 94, 0.3);
}

.floating-btn:hover {
    transform: scale(1.1);
    transition: transform 0.3s ease;
}

.contact-dialog .q-dialog__inner {
    padding: 0;
}

.contact-card {
    max-height: 100vh;
    overflow-y: auto;
}

.contact-header {
    background: linear-gradient(135deg, #f43f5e, #ec4899);
    padding: 2rem;
}

.contact-content {
    padding: 2rem;
}

.contact-option {
    display: flex;
    align-items: center;
    padding: 2rem;
    background: white;
    border-radius: 1rem;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    cursor: pointer;
    transition: all 0.3s ease;
    gap: 1.5rem;
}

.contact-option:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 25px rgba(0, 0, 0, 0.15);
}

.contact-icon {
    width: 4rem;
    height: 4rem;
    border-radius: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.contact-info {
    flex: 1;
}

.contact-details {
    background: rgba(0, 0, 0, 0.02);
    padding: 1rem;
    border-radius: 0.5rem;
    border-left: 3px solid #f43f5e;
}

.secondary-contacts {
    background: white;
    padding: 2rem;
    border-radius: 1rem;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.secondary-option {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 1.5rem;
    background: rgba(244, 63, 94, 0.03);
    border-radius: 1rem;
    cursor: pointer;
    transition: all 0.3s ease;
    gap: 1rem;
}

.secondary-option:hover {
    background: rgba(244, 63, 94, 0.08);
    transform: translateY(-2px);
}

.secondary-icon {
    width: 3rem;
    height: 3rem;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
}

.location-hours {
    border: 1px solid rgba(244, 63, 94, 0.1);
}

.quick-actions {
    background: linear-gradient(135deg, rgba(244, 63, 94, 0.05), rgba(236, 72, 153, 0.05));
    padding: 2rem;
    border-radius: 1rem;
    border: 1px solid rgba(244, 63, 94, 0.1);
}

.success-card {
    min-width: 300px;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .floating-contact {
        bottom: 20px;
        right: 20px;
    }

    .contact-header {
        padding: 1.5rem;
    }

    .contact-content {
        padding: 1rem;
    }

    .contact-option {
        flex-direction: column;
        text-align: center;
        padding: 1.5rem;
    }

    .contact-info {
        margin-bottom: 1rem;
    }

    .location-hours {
        padding: 1.5rem;
    }

    .quick-actions {
        padding: 1.5rem;
    }
}

/* Animation enhancements */
.contact-option {
    animation: fadeInUp 0.6s ease forwards;
}

.contact-option:nth-child(1) {
    animation-delay: 0.1s;
}

.contact-option:nth-child(2) {
    animation-delay: 0.2s;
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

/* Gradient backgrounds */
.bg-gradient-rose-pink {
    background: linear-gradient(135deg, #f43f5e, #ec4899);
}

/* Custom scrollbar for dialog */
.contact-card::-webkit-scrollbar {
    width: 6px;
}

.contact-card::-webkit-scrollbar-track {
    background: rgba(0, 0, 0, 0.05);
}

.contact-card::-webkit-scrollbar-thumb {
    background: linear-gradient(135deg, #f43f5e, #ec4899);
    border-radius: 3px;
}

.contact-card::-webkit-scrollbar-thumb:hover {
    background: linear-gradient(135deg, #e11d48, #db2777);
}
</style>
