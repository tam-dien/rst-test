.. file-id: 50679
.. generated: 2025-11-06T03:45:10.239630Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: text

    console.log("hello")

.. separator: 1

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_26.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. figure:: /images/fig_57.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_84.png
    :align: left
    :width: 50%

    Test only.
.. code-block:: python

    print('hello')
.. code-block:: bash

    echo hello
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_80.png
    :align: right
    :width: 480px

    Test only.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 3

.. code-block:: json

    { "k": "v" }

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_63.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 480px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_87.png
    :align: center
    :width: 240px

    Test only.

.. separator: 6

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 2

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value

.. separator: 6

.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. figure:: /images/fig_80.png
    :align: left
    :width: 120px

    Demo figure.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
