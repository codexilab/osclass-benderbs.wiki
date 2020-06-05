## Starting

Open `item.php` and put it this at the start in PHP code:

### CSS & JS

```php
osc_enqueue_style('lightgallery', 'https://cdn.jsdelivr.net/lightgallery/1.3.9/css/lightgallery.min.css');

osc_add_hook('footer', function() { ?>
	<script src="https://cdn.jsdelivr.net/lightgallery/1.3.9/js/lightgallery.min.js"></script>
	<script>
	$(document).ready(function(){
		$('#lightgallery').lightGallery(); 
	});
	</script>
<?php });
```

This script will dock at the bottom of the footer near the `</body>`.

### Modifying the Carousel

Identify the entire section of the Bootstrap Carousel and replace it with this code:

```php
<?php if (osc_images_enabled_at_items()) : ?>
	
	<?php if (osc_count_item_resources() > 0) : ?>
	<div id="itemCarousel" class="carousel slide mt-3" data-ride="carousel">

		<div id="lightgallery" class="carousel-inner">
			<?php $num = 0; while (osc_has_item_resources()) : $num++; ?>
			<div class="carousel-item<?php if ($num == 1) echo ' active'; ?>" data-responsive="<?php echo osc_resource_url(); ?>" data-src="<?php echo osc_resource_url(); ?>" data-sub-html="<?php echo osc_item_title(); ?>">
				<a href="">
					<img src="<?php echo osc_resource_url(); ?>" class="img-fluid" alt="<?php echo osc_item_title(); ?>">
				</a>
			</div>
			<?php endwhile; ?>
		</div>

		<?php if (osc_count_item_resources() > 1) : ?>
		<a class="carousel-control-prev" href="#itemCarousel" data-slide="prev">
			<span class="carousel-control-prev-icon"></span>
		</a>

		<a class="carousel-control-next" href="#itemCarousel" data-slide="next">
			<span class="carousel-control-next-icon"></span>
		</a>
		<?php endif; ?>
		
	</div>
	<?php endif; // if (osc_count_item_resources() > 0) ?>

	<?php View::newInstance()->_erase('resources'); ?>
	<?php if (osc_count_item_resources() > 1) : ?>
	<div class="scroll-h-auto mt-2">
		<div class="center">
			<div style="width: max-content">
				<ul class="list-inline">
					<?php $num = 0; while (osc_has_item_resources()) : ?>
					<li class="list-inline-item m-1">
						<a href="" data-target="#itemCarousel" data-slide-to="<?php echo $num++; ?>">
							<img width="75" src="<?php echo osc_resource_thumbnail_url(); ?>" alt="<?php echo osc_item_title(); ?>" class="img-fluid img-thumbnail" title="<?php echo osc_item_title(); ?>" />
						</a>
					</li>
					<?php endwhile; ?>
				</ul>
			</div>
		</div>
	</div>
	<?php endif; // if (osc_count_item_resources() > 1) ?>

<?php endif; // if (osc_images_enabled_at_items()) ?>
```

### Sources

LightGallery using jQuery (from Bootsnipp for bootstrap 4.1.1)
[https://bootsnipp.com/snippets/D0RR1](https://bootsnipp.com/snippets/D0RR1)

jQuery lightgallery
[http://sachinchoolur.github.io/lightGallery/](http://sachinchoolur.github.io/lightGallery/)