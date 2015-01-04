# Адаптация модулей OpenCart 1.5.x к OpenCart 2.0.x

В OpenCart, как и в любом другом программном продукте, смена мажорной версии означает потерю совместимости. Модули под версии 1.5.x больше не подходят для OpenCart 2, их придется адаптировать. Итак, что нужно менять в старых дополнениях. 

## Рендеринг шаблона
Раньше для передачи данных в шаблон надо было менять поле **$data** контроллера, сам шаблон брался из поля **$title**, а вывод осуществлял метод **render**: 
```PHP
$this->data['title'] = $this->language->get('title');
 
if (file_exists(DIR_TEMPLATE . $this->config->get('config_template') . '/template/module/example.tpl')) {
	$this->template = $this->config->get('config_template') . '/template/module/example.tpl';
} else {
	$this->template = 'default/template/module/example.tpl';
}
 
$this->render();
```
, то теперь используются локальные переменные метода контроллера:
```PHP
$data = array();
$data['title'] = $this->language->get('title');
 
if (file_exists(DIR_TEMPLATE . $this->config->get('config_template') . '/template/module/example.tpl')) {
	$template = $this->config->get('config_template') . '/template/module/example.tpl';
} else {
	$template = 'default/template/module/example.tpl';
}
 
$this->response->setOutput($this->load->view($template, $data));
```
Иначе теперь стали выводиться хедеры, футеры и другие подчиненные (children) блоки. Например, для страниц в админке было так:
```PHP
$this->children = array(
	'common/header',
	'common/footer'
);
```
, а стало так:
```PHP
$data['header'] = $this->load->controller('common/header');
$data['column_left'] = $this->load->controller('common/column_left');
$data['footer'] = $this->load->controller('common/footer');
```
Обратите внимание, что в админке OpenCart 2 левая колонка выделена в отдельный шаблон.

По-другому теперь осуществляется переадрессация (redirect). Было:
```PHP
$this->redirect($this->url->link('extension/feed', 'token=' . $this->session->data['token'], 'SSL'));
```
, а стало: 
```PHP
$this->response->redirect($this->url->link('extension/feed', 'token=' . $this->session->data['token'], 'SSL'));
```

## Модули оплаты
В контроллере модуля оплаты метод **index** был protected
```PHP
class ControllerPaymentPmethod extends Controller {
	protected function index() {
```
, стал public:
```PHP
class ControllerPaymentPmethod extends Controller {
	public function index() {
```
Платежные модули при успешной оплате обычно меняют статус заказа. Раньше статус менялся так: 
```PHP
$this->model_checkout_order->confirm($order_id, $order_status_id, 'Pmethod');
```
, а начиная с версии 2 - вот так:
```PHP
$this->model_checkout_order->addOrderHistory($order_id, $order_status_id);
```