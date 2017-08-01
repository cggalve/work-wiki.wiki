// Homepage Featured Property Virtual Tour
    $IDX_slideshowWrapper = jQuery('.IDX-slideshowWrapper');
    $featured_property_target = jQuery('#homepage-featured-property');
    if($IDX_slideshowWrapper.length && $featured_property_target.length){
        $html = '';
        $IDX_slideshowWrapper.find('a').each(function(key, data){
            $d = jQuery(data);
            $url = $d.attr('href');
            $address1 = jQuery.trim($d.find('.IDX-slideshowAddress').text());
            $address2 = jQuery.trim($d.find('.IDX-slideshowCityStateZip').text());
            $price = jQuery.trim($d.find('.IDX-slideshowPrice').text());
            $image_src = $d.find('img').attr('src');

            $html += '';
        });

        $featured_property_target.append($html);
    }
