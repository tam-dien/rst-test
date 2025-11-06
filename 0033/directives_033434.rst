.. file-id: 33434
.. generated: 2025-11-06T03:45:07.145309Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_68.png
    :align: left
    :width: 50%

    Demo figure.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 120px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: yaml

    key: value
.. figure:: /images/fig_98.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 480px
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_61.png
    :align: center
    :width: 120px

    Sample caption.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/fig_40.png
    :align: center
    :width: 75%

    Sample caption.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. figure:: /images/fig_75.png
    :align: left
    :width: 240px

    Demo figure.
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 120px
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_9.png
    :alt: diagram
    :align: left
    :width: 480px

.. separator: 3

.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
