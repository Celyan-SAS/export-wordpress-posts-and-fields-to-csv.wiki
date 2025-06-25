Exemples pour ajouter des colonnes dans l'export en CSV pour les JNA de la MdA : 

```
function jna_lieux_export_additions_header( $header_fields_a, $post_type ) {
    if( 'jna_lieux' != $post_type ) {
        return $header_fields_a;
    }
    $header_fields_a['prenom'] = '"prenom"';
    $header_fields_a['nom'] = '"nom"';
    $header_fields_a['email'] = '"email"';

    return $header_fields_a;
}
add_filter( 'wpc_export_header', 'jna_lieux_export_additions_header', 11, 2 );

function jna_lieux_export_fields_post_acf( $line, $post_ID, $post_type ){
    if( $post_type == 'jna_lieux' ) {

        $utilisateur_lieu = get_field( 'utilisateur_lieu', $post_ID );

        $prenom = get_user_meta( $utilisateur_lieu, 'first_name', true );
        $nom = get_user_meta( $utilisateur_lieu, 'last_name', true );

        $user_info = get_userdata($utilisateur_lieu);
        $mailadresje = $user_info->user_email;

        $line['userprenom']		= '"'.$prenom.'";';
        $line['usernom']		= '"'.$nom.'";';
        $line['useremail']		= '"'.$mailadresje.'";';

    }
	
    return $line;
}
add_filter( 'wpc_export_line', 'jna_lieux_export_fields_post_acf', 11, 3 );

function jna_lieux_export_order($order_fields, $post_type){
	if( $post_type == 'jna_lieux' ) {
		$order_fields[] = "userprenom";
		$order_fields[] = "usernom";
		$order_fields[] = "useremail";
	}	
	return $order_fields;
}
add_filter( 'wpc_export_order', 'jna_lieux_export_order', 11, 2 );

function jna_artistes_export_additions_header( $header_fields_a, $post_type ) {
    if( 'jna_artistes' != $post_type ) {
        return $header_fields_a;
    }
    $header_fields_a['ville'] = '"ville"';
    $header_fields_a['codepostal'] = '"codepostal"';

    return $header_fields_a;
}
add_filter( 'wpc_export_header', 'jna_artistes_export_additions_header', 11, 2 );

function jna_artistes_export_fields_post_acf( $line, $post_ID, $post_type ){
    if( $post_type == 'jna_artistes' ) {

        $ville = get_field( 'ville', $post_ID );
        $ville_term = get_term( $ville );
        $ville_term_id = $ville_term->term_id;
        $codepostal = get_field( 'code_postal', 'term_' . $ville_term_id );

        $line['codepostal']		= '"'.$codepostal.'";';
        $line['ville']		= '"'.$ville_term->name.'";';

    }
	
    return $line;
}
add_filter( 'wpc_export_line', 'jna_artistes_export_fields_post_acf', 11, 3 );

function jna_artistes_export_order($order_fields, $post_type){
	if( $post_type == 'jna_artistes' ) {
		$order_fields[] = "codepostal";
		$order_fields[] = "ville";
	}	
	return $order_fields;
}
add_filter( 'wpc_export_order', 'jna_artistes_export_order', 11, 2 );
```