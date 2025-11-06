.. file-id: 16895
.. generated: 2025-11-06T03:45:04.034730Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 240px

.. separator: 7

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 10

.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_66.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_98.png
    :align: left
    :width: 120px

    Test only.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_66.png
    :align: right
    :width: 120px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 50%

.. separator: 4

.. code-block:: json

    { "k": "v" }

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 480px

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_94.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_13.png
    :align: center
    :width: 75%

    Test only.
.. figure:: /images/fig_23.png
    :align: right
