# DM-LAB-15-SQLite-et-Android-Gestion-simple-des-tudiants

Aperçu
Réaliser une application Android minimale de gestion des étudiants basée sur une base SQLite embarquée. Le travail couvre une couche métier (modèle), une couche d’accès aux données (SQLiteOpenHelper + service CRUD), puis une couche présentation (test Logcat puis interface graphique).

---

Objectifs d’apprentissage
Créer un modèle métier Etudiant.
Initialiser une base SQLite locale avec SQLiteOpenHelper.
Implémenter des opérations CRUD via un service dédié.
Tester les services via Logcat.
Développer une interface simple (Ajouter, Chercher, Supprimer).

---

Pré-requis
Android Studio
Java (classes, méthodes, listes)
Connaissances de base sur Activity et layout XML


---

Architecture cible
Packages à obtenir :
projet.fst.ma.app.classes
projet.fst.ma.app.util
projet.fst.ma.app.service
projet.fst.ma.app (Activity)

![Import OVA](https://github.com/user-attachments/assets/971201dc-066a-43a2-bc2d-acb3806d1cb2)

---

Tâche 1 — Couche métier : modèle Etudiant
Étape 1.1 — Créer le projet
Créer un projet Android Studio nommé app.
Renseigner ma.fst.projet comme Company Domain (information de création).
Étape 1.2 — Créer la classe Etudiant
Créer Etudiant.java dans projet.fst.ma.app.classes.
Uploaded Image
package projet.fst.ma.app.classes;

public class Etudiant {
    private int id;
    private String nom;
    private String prenom;

    public Etudiant(String nom, String prenom) {
        this.nom = nom;
        this.prenom = prenom;
    }

    public Etudiant() { }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getNom() {
        return nom;
    }

    public void setNom(String nom) {
        this.nom = nom;
    }

    public String getPrenom() {
        return prenom;
    }

    public void setPrenom(String prenom) {
        this.prenom = prenom;
    }
}`


---
Tâche 2 — Accès aux données : SQLiteOpenHelper + Service CRUD
Étape 2.1 — Créer MySQLiteHelper
Créer MySQLiteHelper.java dans projet.fst.ma.app.util.
package projet.fst.ma.app.util;

import android.content.Context;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;

public class MySQLiteHelper extends SQLiteOpenHelper {

    private static final int DATABASE_VERSION = 1;
    private static final String DATABASE_NAME = "ecole";

    private static final String CREATE_TABLE_ETUDIANT =
            "create table etudiant(" +
                    "id INTEGER primary key autoincrement," +
                    "nom TEXT," +
                    "prenom TEXT)";

    public MySQLiteHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(CREATE_TABLE_ETUDIANT);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP table if exists etudiant");
        this.onCreate(db);
    }
}
Explication rapide :
DATABASE_NAME = "ecole" : nom du fichier SQLite généré.
onCreate : création de la table etudiant.
onUpgrade : stratégie simple (drop + recreate) utile en TP.
Étape 2.2 — Créer EtudiantService (CRUD)
Créer EtudiantService.java dans projet.fst.ma.app.service.
package projet.fst.ma.app.service;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.util.Log;

import java.util.ArrayList;
import java.util.List;

import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.util.MySQLiteHelper;

public class EtudiantService {

    private static final String TABLE_NAME = "etudiant";

    private static final String KEY_ID = "id";
    private static final String KEY_NOM = "nom";
    private static final String KEY_PRENOM = "prenom";

    private static final String[] COLUMNS = {KEY_ID, KEY_NOM, KEY_PRENOM};

    private final MySQLiteHelper helper;

    public EtudiantService(Context context) {
        this.helper = new MySQLiteHelper(context);
    }

    public void create(Etudiant e) {
        SQLiteDatabase db = this.helper.getWritableDatabase();
        ContentValues values = new ContentValues();
        values.put(KEY_NOM, e.getNom());
        values.put(KEY_PRENOM, e.getPrenom());

        db.insert(TABLE_NAME, null, values);
        Log.d("insert", e.getNom());

        db.close();
    }

    public void update(Etudiant e) {
        SQLiteDatabase db = this.helper.getWritableDatabase();
        ContentValues values = new ContentValues();
        values.put(KEY_ID, e.getId());
        values.put(KEY_NOM, e.getNom());
        values.put(KEY_PRENOM, e.getPrenom());

        db.update(TABLE_NAME, values, "id = ?", new String[]{e.getId() + ""});
        db.close();
    }

    public Etudiant findById(int id) {
        Etudiant e = null;
        SQLiteDatabase db = this.helper.getReadableDatabase();

        Cursor c = db.query(
                TABLE_NAME,
                COLUMNS,
                "id = ?",
                new String[]{String.valueOf(id)},
                null,
                null,
                null,
                null
        );

        if (c.moveToFirst()) {
            e = new Etudiant();
            e.setId(c.getInt(0));
            e.setNom(c.getString(1));
            e.setPrenom(c.getString(2));
        }

        c.close();
        db.close();
        return e;
    }

    public void delete(Etudiant e) {
        SQLiteDatabase db = this.helper.getWritableDatabase();
        db.delete(TABLE_NAME, "id = ?", new String[]{String.valueOf(e.getId())});
        db.close();
    }

    public List<Etudiant> findAll() {
        List<Etudiant> eds = new ArrayList<>();
        String req = "select * from " + TABLE_NAME;

        SQLiteDatabase db = this.helper.getReadableDatabase();
        Cursor c = db.rawQuery(req, null);

        if (c.moveToFirst()) {
            do {
                Etudiant e = new Etudiant();
                e.setId(c.getInt(0));
                e.setNom(c.getString(1));
                e.setPrenom(c.getString(2));
                eds.add(e);
                Log.d("id = ", e.getId() + "");
            } while (c.moveToNext());
        }

        c.close();
        db.close();
        return eds;
    }
}
Explication rapide :
create : insertion via ContentValues.
findById : lecture par query(...) et reconstruction d’un objet Etudiant.
findAll : lecture complète via rawQuery(...) et liste List<Etudiant>.
Vérification

