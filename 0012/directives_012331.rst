.. file-id: 12331
.. generated: 2025-11-06T03:45:03.205010Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_23.png
    :align: center
    :width: 120px

    Demo figure.
.. figure:: /images/fig_18.png
    :align: right
    :width: 75%

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. code-block:: json

    { "k": "v" }
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 480px
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 75%
.. code-block:: text

    console.log("hello")
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 75%
.. code-block:: yaml

    key: value

.. separator: 10

.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 240px
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 75%

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 7

.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_67.png
    :align: right
    :width: 240px
