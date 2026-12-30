# MuleGuard Virtual Bank

An early-stage college project exploring detection of financial fraud and mule accounts, built with AI coding tools.

**Live demo:** https://muleguard-virtual-bank.vercel.app

## What's inside
- `backend/` and `frontend/`: the web application
- `synthetic_data_generator.py`: creates synthetic banking data, including mule-like behaviour
- `DATABASE_DOCUMENTATION.md`: database details

## Generate sample data
You need Python 3.7+ and PostgreSQL 12+.

```bash
pip install psycopg2-binary faker
cp .env.example .env   # then add your database details
python synthetic_data_generator.py
```

See `GENERATOR_README.md` for options.

## License
MIT
